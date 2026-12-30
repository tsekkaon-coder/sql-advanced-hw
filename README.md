# Домашнее задание к занятию «Индексы» — Сомова Виктория

## Задание 1. Какую часть объёма таблиц занимают индексы?

В базе `sakila` индексы занимают **35,35 % общего объёма данных и индексов**. Если за базу сравнения взять только данные таблиц, отношение составит **54,68 %**. Оба значения получены до создания индекса из задания 2.

```sql
SELECT
    ROUND(100.0 * SUM(index_length) / NULLIF(SUM(data_length), 0), 2)
        AS index_to_data_pct,
    ROUND(100.0 * SUM(index_length) / NULLIF(SUM(data_length + index_length), 0), 2)
        AS index_share_of_total_pct
FROM information_schema.tables
WHERE table_schema = 'sakila'
  AND table_type = 'BASE TABLE';
```

Первый столбец показывает, сколько байтов индексов приходится на 100 байтов данных, второй — сколько байтов из каждых 100 в общем объёме приходится на индексы. Суммирование до деления учитывает размер каждой таблицы. Фильтр `BASE TABLE` исключает представления.

Для InnoDB эти размеры приблизительны. Строки хранятся в кластерном индексе, и его объём входит в `DATA_LENGTH`. В `INDEX_LENGTH` учитываются вторичные индексы. [Описание полей INFORMATION_SCHEMA.TABLES](https://dev.mysql.com/doc/refman/8.4/en/information-schema-tables-table.html)

## Задание 2. Анализ и оптимизация запроса

Проверка выполнена в MySQL Community Server 8.4.13.1 на учебной базе Sakila. Время в таблице — время до последней строки корневого узла `EXPLAIN ANALYZE` в одном локальном запуске.

| Запрос | Что возвращает одна строка | Строк результата | Время, мс |
| --- | --- | ---: | ---: |
| Исходный | Уникальное сочетание ФИО и вычисленной оконной суммы | 391 | 5 677 |
| С сохранением результата | То же сочетание ФИО и суммы | 391 | 5,75 |
| По фактической аренде | Сумма за день для пары «клиент — фильм» | 634 | 6,51 |

### Исходный план и узкие места

```sql
EXPLAIN ANALYZE
SELECT DISTINCT
    CONCAT(c.last_name, ' ', c.first_name) AS customer_name,
    SUM(p.amount) OVER (PARTITION BY c.customer_id, f.title) AS total_amount
FROM payment p, rental r, customer c, inventory i, film f
WHERE DATE(p.payment_date) = '2005-07-30'
  AND p.payment_date = r.rental_date
  AND r.customer_id = c.customer_id
  AND i.inventory_id = r.inventory_id;
```

<details>
<summary>Полный вывод EXPLAIN ANALYZE</summary>

```text
-> Table scan on <temporary>  (cost=2.5..2.5 rows=0) (actual time=5677..5677 rows=391 loops=1)
    -> Temporary table with deduplication  (cost=0..0 rows=0) (actual time=5677..5677 rows=391 loops=1)
        -> Window aggregate with buffering: sum(payment.amount) OVER (PARTITION BY c.customer_id,f.title )   (actual time=2455..5475 rows=642000 loops=1)
            -> Sort: c.customer_id, f.title  (actual time=2455..2577 rows=642000 loops=1)
                -> Stream results  (cost=10.5e+6 rows=16.3e+6) (actual time=0.571..1799 rows=642000 loops=1)
                    -> Nested loop inner join  (cost=10.5e+6 rows=16.3e+6) (actual time=0.565..1557 rows=642000 loops=1)
                        -> Nested loop inner join  (cost=8.89e+6 rows=16.3e+6) (actual time=0.56..1367 rows=642000 loops=1)
                            -> Nested loop inner join  (cost=7.26e+6 rows=16.3e+6) (actual time=0.55..1158 rows=642000 loops=1)
                                -> Inner hash join (no condition)  (cost=1.61e+6 rows=16.1e+6) (actual time=0.536..50.9 rows=634000 loops=1)
                                    -> Filter: (cast(p.payment_date as date) = '2005-07-30')  (cost=1.68 rows=16086) (actual time=0.217..6.83 rows=634 loops=1)
                                        -> Table scan on p  (cost=1.68 rows=16086) (actual time=0.203..4.16 rows=16044 loops=1)
                                    -> Hash
                                        -> Covering index scan on f using idx_title  (cost=103 rows=1000) (actual time=0.0277..0.193 rows=1000 loops=1)
                                -> Covering index lookup on r using rental_date (rental_date=p.payment_date)  (cost=0.25 rows=1.01) (actual time=0.00115..0.00159 rows=1.01 loops=634000)
                            -> Single-row index lookup on c using PRIMARY (customer_id=r.customer_id)  (cost=250e-6 rows=1) (actual time=167e-6..190e-6 rows=1 loops=642000)
                        -> Single-row covering index lookup on i using PRIMARY (inventory_id=r.inventory_id)  (cost=250e-6 rows=1) (actual time=145e-6..170e-6 rows=1 loops=642000)
```

</details>

1. **Полный просмотр платежей.** Узел `Table scan on p` прочитал 16 044 строки. После фильтра по дате осталось 634. В исходной схеме индекс по дате платежа отсутствует. Выражение `DATE(p.payment_date)` также мешает использовать обычный индекс по этому столбцу для поиска по диапазону.
2. **Каждый платёж соединяется со всем каталогом.** Для `film` отсутствует условие соединения. Узел `Inner hash join (no condition)` выдал 634 × 1 000 = 634 000 строк. Для каждой из них MySQL выполнил поиск аренды по времени.
3. **Время операции не идентифицирует аренду.** Одна отметка времени может принадлежать нескольким арендам. В этом запуске соединение по времени увеличило поток с 634 000 до 642 000 строк. Связь между платежом и оплаченной арендой в Sakila хранится в `payment.rental_id`. [Структура таблицы payment](https://dev.mysql.com/doc/sakila/en/sakila-structure-tables-payment.html)
4. **Сортировка и окно обрабатывают размноженные строки.** Узлы `Sort` и `Window aggregate with buffering` получили по 642 000 строк. В конце `DISTINCT` оставил 391 уникальную пару «ФИО — сумма». Название фильма в вывод не входит: две одинаковые суммы одного клиента могут слиться в одну строку.

### Индекс для отбора платежей за день

```sql
CREATE INDEX idx_payment_date ON payment (payment_date);
```

В обеих версиях ниже дата задаётся полуоткрытым интервалом: от полуночи 30 июля включительно до полуночи 31 июля исключительно. Индекс создаётся один раз. Для соединений по первичным ключам используются индексы, уже имеющиеся в Sakila.

### Оптимизация с сохранением исходного результата

В исходном запросе сумма клиента повторяется для каждого названия фильма. Если в каталоге несколько фильмов с одним названием, оконная сумма для этого названия умножается на их количество. Поэтому можно сначала посчитать суммы по клиентам и количества по названиям, а затем соединить только агрегаты. В Sakila все 1 000 названий различны, и остаётся единственный множитель, равный 1.

```sql
EXPLAIN ANALYZE
WITH customer_totals AS (
    SELECT r.customer_id, SUM(p.amount) AS amount
    FROM payment AS p
    JOIN rental AS r    ON r.rental_date = p.payment_date
    JOIN inventory AS i ON i.inventory_id = r.inventory_id
    WHERE p.payment_date >= '2005-07-30'
      AND p.payment_date <  '2005-07-31'
    GROUP BY r.customer_id
),
title_counts AS (
    SELECT COUNT(*) AS copies
    FROM film
    GROUP BY title
),
multipliers AS (
    SELECT DISTINCT copies FROM title_counts
)
SELECT DISTINCT
    CONCAT(c.last_name, ' ', c.first_name) AS customer_name,
    t.amount * m.copies AS total_amount
FROM customer_totals AS t
JOIN customer AS c ON c.customer_id = t.customer_id
CROSS JOIN multipliers AS m;
```

<details>
<summary>Полный вывод EXPLAIN ANALYZE</summary>

```text
-> Table scan on <temporary>  (cost=192..192 rows=0) (actual time=5.72..5.75 rows=391 loops=1)
    -> Temporary table with deduplication  (cost=190..190 rows=0) (actual time=5.72..5.72 rows=391 loops=1)
        -> Inner hash join (no condition)  (cost=190 rows=0) (actual time=5.55..5.57 rows=391 loops=1)
            -> Table scan on m  (cost=533..548 rows=1000) (actual time=0.48..0.48 rows=1 loops=1)
                -> Materialize CTE multipliers  (cost=533..533 rows=1000) (actual time=0.48..0.48 rows=1 loops=1)
                    -> Table scan on <temporary>  (cost=418..433 rows=1000) (actual time=0.469..0.47 rows=1 loops=1)
                        -> Temporary table with deduplication  (cost=418..418 rows=1000) (actual time=0.467..0.467 rows=1 loops=1)
                            -> Table scan on title_counts  (cost=303..318 rows=1000) (actual time=0.319..0.376 rows=1000 loops=1)
                                -> Materialize CTE title_counts  (cost=303..303 rows=1000) (actual time=0.318..0.318 rows=1000 loops=1)
                                    -> Group aggregate: count(0)  (cost=203 rows=1000) (actual time=0.0229..0.259 rows=1000 loops=1)
                                        -> Covering index scan on film using idx_title  (cost=103 rows=1000) (actual time=0.0178..0.137 rows=1000 loops=1)
            -> Hash
                -> Nested loop inner join  (cost=161 rows=0) (actual time=4.57..4.98 rows=391 loops=1)
                    -> Table scan on t  (cost=2.5..2.5 rows=0) (actual time=4.56..4.59 rows=391 loops=1)
                        -> Materialize CTE customer_totals  (cost=0..0 rows=0) (actual time=4.56..4.56 rows=391 loops=1)
                            -> Table scan on <temporary>  (actual time=4.5..4.53 rows=391 loops=1)
                                -> Aggregate using temporary table  (actual time=4.5..4.5 rows=391 loops=1)
                                    -> Nested loop inner join  (cost=571 rows=634) (actual time=0.079..3.97 rows=642 loops=1)
                                        -> Nested loop inner join  (cost=349 rows=634) (actual time=0.0714..2.79 rows=642 loops=1)
                                            -> Filter: ((r.rental_date >= TIMESTAMP'2005-07-30 00:00:00') and (r.rental_date < TIMESTAMP'2005-07-31 00:00:00'))  (cost=127 rows=634) (actual time=0.0583..0.31 rows=634 loops=1)
                                                -> Covering index range scan on r using rental_date over ('2005-07-30 00:00:00' <= rental_date < '2005-07-31 00:00:00')  (cost=127 rows=634) (actual time=0.0561..0.22 rows=634 loops=1)
                                            -> Index lookup on p using idx_payment_date (payment_date=r.rental_date)  (cost=0.25 rows=1) (actual time=0.00273..0.00378 rows=1.01 loops=634)
                                        -> Single-row covering index lookup on i using PRIMARY (inventory_id=r.inventory_id)  (cost=0.25 rows=1) (actual time=0.00159..0.00161 rows=1 loops=642)
                    -> Single-row index lookup on c using PRIMARY (customer_id=t.customer_id)  (cost=0.25 rows=1) (actual time=880e-6..900e-6 rows=1 loops=391)
```

</details>

Соединение платежей с арендами обработало 642 совпадения, после группировки осталось 391. Проверка через `EXCEPT` в обе стороны дала **0 расхождений** с исходной выборкой. Эта версия сохраняет в том числе соединение по времени.

### Расчёт оплаты по клиенту и арендованному фильму

Если требуется узнать, сколько клиент заплатил за каждый фильм, меняется смысл соединений. По `payment.rental_id` находим оплаченную аренду, по `rental.inventory_id` — экземпляр, а по `inventory.film_id` — фильм. Клиент определяется по платежу. Платежи без привязки к аренде исключаются. Идентификаторы в группировке различают однофамильцев и фильмы с одинаковым названием.

```sql
EXPLAIN ANALYZE
SELECT
    c.customer_id,
    CONCAT(c.last_name, ' ', c.first_name) AS customer_name,
    f.film_id,
    f.title,
    SUM(p.amount) AS total_amount
FROM payment AS p
JOIN rental AS r    ON r.rental_id = p.rental_id
JOIN inventory AS i ON i.inventory_id = r.inventory_id
JOIN film AS f      ON f.film_id = i.film_id
JOIN customer AS c  ON c.customer_id = p.customer_id
WHERE p.payment_date >= '2005-07-30'
  AND p.payment_date <  '2005-07-31'
GROUP BY c.customer_id, c.last_name, c.first_name, f.film_id, f.title;
```

<details>
<summary>Полный вывод EXPLAIN ANALYZE</summary>

```text
-> Table scan on <temporary>  (actual time=6.42..6.51 rows=634 loops=1)
    -> Aggregate using temporary table  (actual time=6.42..6.42 rows=634 loops=1)
        -> Nested loop inner join  (cost=1173 rows=634) (actual time=0.262..5.18 rows=634 loops=1)
            -> Nested loop inner join  (cost=951 rows=634) (actual time=0.251..4.32 rows=634 loops=1)
                -> Nested loop inner join  (cost=729 rows=634) (actual time=0.247..3.52 rows=634 loops=1)
                    -> Nested loop inner join  (cost=507 rows=634) (actual time=0.242..2.13 rows=634 loops=1)
                        -> Filter: (p.rental_id is not null)  (cost=286 rows=634) (actual time=0.236..0.966 rows=634 loops=1)
                            -> Index range scan on p using idx_payment_date over ('2005-07-30 00:00:00' <= payment_date < '2005-07-31 00:00:00'), with index condition: ((p.payment_date >= TIMESTAMP'2005-07-30 00:00:00') and (p.payment_date < TIMESTAMP'2005-07-31 00:00:00'))  (cost=286 rows=634) (actual time=0.235..0.922 rows=634 loops=1)
                        -> Single-row index lookup on c using PRIMARY (customer_id=p.customer_id)  (cost=0.25 rows=1) (actual time=0.0017..0.00172 rows=1 loops=634)
                    -> Single-row index lookup on r using PRIMARY (rental_id=p.rental_id)  (cost=0.25 rows=1) (actual time=0.00206..0.00208 rows=1 loops=634)
                -> Single-row index lookup on i using PRIMARY (inventory_id=r.inventory_id)  (cost=0.25 rows=1) (actual time=0.00113..0.00114 rows=1 loops=634)
            -> Single-row index lookup on f using PRIMARY (film_id=i.film_id)  (cost=0.25 rows=1) (actual time=0.00114..0.00116 rows=1 loops=634)
```

</details>

Узел `Index range scan on p using idx_payment_date` прочитал 634 платежа. Каждый поиск клиента, аренды, экземпляра и фильма вернул одну строку по первичному ключу. На вход группировки поступили 634 строки. Сумма по всем полученным группам — **2 840,66**. Это совпадает с суммой 634 платежей за день, связанных с арендой.

## Задание 3*. Какие типы индексов PostgreSQL отсутствуют в MySQL?

В PostgreSQL встроены шесть методов индексирования: B-tree, Hash, GiST, SP-GiST, GIN и BRIN. Поддержка B-tree и Hash есть и в MySQL, хотя она зависит от движка таблицы. Например, MEMORY поддерживает оба метода. Остальные четыре метода в штатном MySQL 8.4 отсутствуют.

| Метод PostgreSQL | Что индексирует и для каких запросов подходит |
| --- | --- |
| **GiST** | Обобщённое поисковое дерево. Например, для диапазонов дат ускоряет поиск интервалов, пересекающихся с заданным. |
| **SP-GiST** | Разбивает пространство значений на области. Например, позволяет организовать точки в дерево квадрантов для пространственного поиска. |
| **GIN** | Хранит для каждого элемента ссылки на строки, в которых он встречается. Подходит для поиска элемента в массиве, ключей и значений в `jsonb`, слов в `tsvector`. |
| **BRIN** | Хранит сводные сведения о диапазонах физических блоков таблицы. Например, в журнале, упорядоченном по времени записи, помогает пропустить блоки за пределами нужного периода. |

PostgreSQL также поставляет расширение `bloom`, которое добавляет отдельный метод доступа. В MySQL есть собственные полнотекстовые и пространственные индексы. Сходство решаемых задач не означает, что движки используют один и тот же метод. [Типы индексов PostgreSQL](https://www.postgresql.org/docs/current/indexes-types.html) · [Типы индексов MySQL по движкам](https://dev.mysql.com/doc/refman/8.4/en/create-index.html)
