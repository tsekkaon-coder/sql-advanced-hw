# Система мониторинга Zabbix. Часть 2 — Сомова Виктория

**Практическая работа по репликации MySQL.** На двух экземплярах MySQL Community Server 8.4.13.1 проверены схемы A → B и A ⇄ B. Оба экземпляра запущены на одном компьютере с отдельными каталогами данных. На скриншотах рядом показаны фрагменты конфигурации и фактический вывод клиента `mysql` для каждого узла.

## Задание 1. Чем различаются master-slave и master-master

| | Master-slave (A → B) | Master-master (A ⇄ B) |
| --- | --- | --- |
| Куда пишет приложение | На A. Реплику B можно использовать для чтения. | На любой из двух узлов. Каждый передаёт свои изменения соседу. |
| Как движутся данные | B получает события из двоичного журнала A и применяет их у себя. | Работают два канала. A получает события B, а B получает события A. GTID позволяет пропустить уже выполненную транзакцию, когда она вернётся к своему источнику. |
| Что увидит читатель | При асинхронной передаче свежая запись может уже быть на A, но ещё не появиться на B. | Та же задержка возможна в обе стороны. Если приложения одновременно изменят одну строку на разных узлах, данные могут разойтись. |
| Что происходит при отказе узла | Для записи через B нужно проверить, какие транзакции он успел получить, изолировать прежний источник и переключить приложение. | Оставшийся узел может принимать запись. Перед возвратом второго узла нужно проверить расхождения и состояние обоих каналов. |

## Задание 2. Односторонняя репликация A → B

У A адрес `127.0.0.1:43161` и `server_id=101`, у B — `127.0.0.1:43162` и `server_id=102`. Оба сервера стартовали с пустыми базами. На обоих включены двоичный журнал, GTID и запись полученных по репликации транзакций в локальный журнал. На B заданы `read_only=ON` и `super_read_only=ON`: клиентская запись запрещена, а поток репликации может применять изменения.

![Конфигурация A и B и значения настроек на работающих серверах](01-source-replica-config.png)

На каждом узле до включения защиты записи создана локальная учётная запись для чтения журнала. У каждого узла свой пароль. В примерах пароли заменены заполнителями.

```sql
-- В административном сеансе на каждом узле
SET SESSION sql_log_bin = 0;
CREATE USER 'repl'@'127.0.0.1' IDENTIFIED BY '<пароль этого узла>' REQUIRE SSL;
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'127.0.0.1';
SET SESSION sql_log_bin = 1;
```

На B указываем A как источник. Параметр `SOURCE_AUTO_POSITION=1` включает выбор начальной позиции по GTID.

```sql
-- B
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = '127.0.0.1', SOURCE_PORT = 43161,
    SOURCE_USER = 'repl', SOURCE_PASSWORD = '<пароль на A>',
    SOURCE_SSL = 1, SOURCE_AUTO_POSITION = 1;
START REPLICA;
SHOW REPLICA STATUS\G
```

### Проверка

```sql
-- A
CREATE DATABASE lab;
CREATE TABLE lab.events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    origin CHAR(1) NOT NULL,
    stage VARCHAR(24) NOT NULL
) ENGINE=InnoDB;
INSERT INTO lab.events (origin, stage) VALUES ('A', 'source-replica');
SELECT @@GLOBAL.gtid_executed;

-- B: подставляем набор GTID, полученный с A после INSERT.
SELECT WAIT_FOR_EXECUTED_GTID_SET('<GTID с A>', 15);
SELECT id, origin, stage FROM lab.events ORDER BY id;
```

Ожидание вернуло `0`: B применил транзакцию до истечения тайм-аута. На обоих узлах появилась строка `1 | A | source-replica`. На B оба потока работают (`Replica_IO_Running=Yes`, `Replica_SQL_Running=Yes`), источник имеет ID 101. Попытка такого же клиентского `INSERT` непосредственно на B завершилась ошибкой **1290** из-за `super_read_only`. На A входящий канал отсутствует.

![Проверка передачи первой строки, состояния канала и запрета записи на B](02-source-replica-check.png)

## Задание 3*. Двусторонняя репликация A ⇄ B

К работающему каналу A → B добавлен обратный канал B → A. Для новых автоматически создаваемых ключей A использует нечётные числа, B — чётные. Это устраняет пересечение автоматически выданных ID в данном стенде. Одновременное изменение одной строки или нарушение другого уникального ограничения всё ещё требует разрешения конфликта приложением.

```sql
-- B: разрешаем запись и задаём чётные ID.
SET PERSIST super_read_only = OFF;
SET PERSIST read_only = OFF;
SET PERSIST auto_increment_increment = 2;
SET PERSIST auto_increment_offset = 2;

-- A: задаём нечётные ID и подключаем B как источник.
SET PERSIST auto_increment_increment = 2;
SET PERSIST auto_increment_offset = 1;
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = '127.0.0.1', SOURCE_PORT = 43162,
    SOURCE_USER = 'repl', SOURCE_PASSWORD = '<пароль на B>',
    SOURCE_SSL = 1, SOURCE_AUTO_POSITION = 1;
START REPLICA;
```

В новых соединениях проверены значения шага и смещения. На A команда `SHOW REPLICA STATUS` показывает источник 102, на B — источник 101. На каждом узле оба потока имеют состояние `Yes`, коды последних ошибок равны нулю.

![Режим записи, параметры AUTO_INCREMENT и состояние обоих каналов](03-dual-primary-config.png)

### Проверка записи с обоих узлов

```sql
-- Новое соединение с A
INSERT INTO lab.events (origin, stage) VALUES ('A', 'dual-primary');
-- После применения этой транзакции на B, в новом соединении с B
INSERT INTO lab.events (origin, stage) VALUES ('B', 'dual-primary');
-- После применения транзакции B на A, выполнить на каждом узле
SELECT id, origin, stage FROM lab.events ORDER BY id;
```

После каждой вставки на принимающем узле выполнено ожидание GTID источника. Оба ожидания вернули `0`. Запись с A получила ID **3** и появилась на B. Запись с B получила ID **4** и появилась на A. Итоговые выборки на узлах совпали по всем трём столбцам.

![Итоговые таблицы на A и B после проверки в обоих направлениях](04-dual-primary-check.png)

Документация MySQL — [настройка репликации с GTID](https://dev.mysql.com/doc/refman/8.4/en/replication-gtids-howto.html) и [поля SHOW REPLICA STATUS](https://dev.mysql.com/doc/refman/8.4/en/show-replica-status.html).
