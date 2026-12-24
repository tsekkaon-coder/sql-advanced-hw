# Домашнее задание к занятию «Расширенные возможности SQL» — Сомова Виктория

Запросы рассчитаны на MySQL 8.0 и учебную [базу Sakila](https://dev.mysql.com/doc/sakila/en/sakila-installation.html). Перед выполнением выберите базу командой `USE sakila;`.

## Задание 1. Магазины, за которыми закреплено более 300 покупателей

Сначала считаю покупателей по `customer.store_id`, затем присоединяю сотрудников и город по адресу магазина. Так каждый сотрудник магазина получает в результате одну строку с верным числом покупателей.

```sql
WITH customer_counts AS (
    SELECT store_id, COUNT(*) AS customer_count
    FROM customer
    GROUP BY store_id
    HAVING COUNT(*) > 300
)
SELECT s.store_id, st.last_name, st.first_name, c.city, cc.customer_count
FROM customer_counts AS cc
JOIN store AS s ON s.store_id = cc.store_id
JOIN staff AS st ON st.store_id = s.store_id
JOIN address AS a ON a.address_id = s.address_id
JOIN city AS c ON c.city_id = a.city_id
ORDER BY s.store_id, st.staff_id;
```

| Магазин | Фамилия | Имя | Город | Покупателей |
| --- | --- | --- | --- | --- |
| 1 | Hillyer | Mike | Lethbridge | 326 |

## Задание 2. Фильмы продолжительнее среднего

```sql
SELECT COUNT(*) AS longer_film_count
FROM film
WHERE length > (SELECT AVG(length) FROM film);
```

**Результат:** 489 фильмов.

## Задание 3. Месяц с наибольшей суммой платежей и число аренд

Выручку считаю по дате платежа, аренды — по дате выдачи. Год входит в ключ группировки. Если несколько месяцев делят первое место, запрос вернёт каждый из них.

```sql
WITH monthly_payments AS (
    SELECT DATE_FORMAT(payment_date, '%Y-%m') AS month_key,
           SUM(amount) AS revenue
    FROM payment
    GROUP BY month_key
),
monthly_rentals AS (
    SELECT DATE_FORMAT(rental_date, '%Y-%m') AS month_key,
           COUNT(*) AS rental_count
    FROM rental
    GROUP BY month_key
)
SELECT p.month_key, p.revenue, COALESCE(r.rental_count, 0) AS rental_count
FROM monthly_payments AS p
LEFT JOIN monthly_rentals AS r ON r.month_key = p.month_key
WHERE p.revenue = (SELECT MAX(revenue) FROM monthly_payments)
ORDER BY p.month_key;
```

| Месяц | Сумма платежей | Аренд |
| --- | --- | --- |
| 2005-07 | 28368.91 | 6709 |

## Задание 4*. Продажи и премия каждого продавца

За одну продажу считаю одну запись в `payment`. Благодаря `LEFT JOIN` сотрудник без платежей тоже попадёт в результат с нулём продаж. При ровно 8000 продаж премия не начисляется.

```sql
SELECT st.staff_id, st.last_name, st.first_name,
       COUNT(p.payment_id) AS sales_count,
       CASE WHEN COUNT(p.payment_id) > 8000 THEN 'Да' ELSE 'Нет' END AS `Премия`
FROM staff AS st
LEFT JOIN payment AS p ON p.staff_id = st.staff_id
GROUP BY st.staff_id, st.last_name, st.first_name
ORDER BY st.staff_id;
```

| ID продавца | Фамилия | Имя | Продаж | Премия |
| --- | --- | --- | --- | --- |
| 1 | Hillyer | Mike | 8054 | Да |
| 2 | Stephens | Jon | 7990 | Нет |

## Задание 5*. Фильмы, которые ни разу не брали в аренду

Для каждого фильма проверяю все его экземпляры. Если хотя бы один выдавался, `NOT EXISTS` исключает фильм. В выборку также входят фильмы, у которых нет экземпляров в `inventory`.

```sql
SELECT f.film_id, f.title
FROM film AS f
WHERE NOT EXISTS (
    SELECT 1
    FROM inventory AS i
    JOIN rental AS r ON r.inventory_id = i.inventory_id
    WHERE i.film_id = f.film_id
)
ORDER BY f.title, f.film_id;
```

**Результат:** 42 фильма.

<details>
<summary>Полный список фильмов</summary>

| ID фильма | Название |
| --- | --- |
| 14 | ALICE FANTASIA |
| 33 | APOLLO TEEN |
| 36 | ARGONAUTS TOWN |
| 38 | ARK RIDGEMONT |
| 41 | ARSENIC INDEPENDENCE |
| 87 | BOONDOCK BALLROOM |
| 108 | BUTCH PANTHER |
| 128 | CATCH AMISTAD |
| 144 | CHINATOWN GLADIATOR |
| 148 | CHOCOLATE DUCK |
| 171 | COMMANDMENTS EXPRESS |
| 192 | CROSSING DIVORCE |
| 195 | CROWDS TELEMARK |
| 198 | CRYSTAL BREAKING |
| 217 | DAZED PUNK |
| 221 | DELIVERANCE MULHOLLAND |
| 318 | FIREHOUSE VIETNAM |
| 325 | FLOATS GARDEN |
| 332 | FRANKENSTEIN STRANGER |
| 359 | GLADIATOR WESTWARD |
| 386 | GUMP DATE |
| 404 | HATE HANDICAP |
| 419 | HOCUS FRIDA |
| 495 | KENTUCKIAN GIANT |
| 497 | KILL BROTHERHOOD |
| 607 | MUPPET MILE |
| 642 | ORDER BETRAYED |
| 669 | PEARL DESTINY |
| 671 | PERDITION FARGO |
| 701 | PSYCHO SHRUNK |
| 712 | RAIDERS ANTITRUST |
| 713 | RAINBOW SHOCK |
| 742 | ROOF CHAMPION |
| 801 | SISTER FREDDY |
| 802 | SKY MIRACLE |
| 860 | SUICIDES SILENCE |
| 874 | TADPOLE PARK |
| 909 | TREASURE COMMAND |
| 943 | VILLAIN DESPERATE |
| 950 | VOLUME HOUSE |
| 954 | WAKE JAWS |
| 955 | WALLS ARTIST |

</details>
