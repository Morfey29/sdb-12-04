# Домашнее задание к занятию «SQL. Часть 2» Дойков А.М.

### Инструкция по выполнению домашнего задания

1. Сделайте fork [репозитория c шаблоном решения](https://github.com/netology-code/sys-pattern-homework) к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/gitlab-hw или https://github.com/имя-вашего-репозитория/8-03-hw).
2. Выполните клонирование этого репозитория к себе на ПК с помощью команды `git clone`.
3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
   - впишите вверху название занятия и ваши фамилию и имя;
   - в каждом задании добавьте решение в требуемом виде: текст/код/скриншоты/ссылка;
   - для корректного добавления скриншотов воспользуйтесь инструкцией [«Как вставить скриншот в шаблон с решением»](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md);
   - при оформлении используйте возможности языка разметки md. Коротко об этом можно посмотреть в [инструкции по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md).
4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`).
5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
6. Любые вопросы задавайте в чате учебной группы и/или в разделе «Вопросы по заданию» в личном кабинете.

Желаем успехов в выполнении домашнего задания.

---

Задание можно выполнить как в любом IDE, так и в командной строке.

### Задание 1

Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию: 
- фамилия и имя сотрудника из этого магазина;
- город нахождения магазина;
- количество пользователей, закреплённых в этом магазине.

```sql
SELECT 
    s2.last_name AS employee_last_name,
    s2.first_name AS employee_first_name,
    ci.city AS store_city,
    COUNT(c.customer_id) AS customer_count
FROM 
    store s
INNER JOIN 
    address a ON s.address_id = a.address_id
INNER JOIN 
    city c ON a.city_id = ci.city_id
INNER JOIN 
    staff st ON s.manager_staff_id = st.staff_id
INNER JOIN 
    customer c ON s.store_id = c.store_id
GROUP BY 
    s.store_id, st.last_name, st.first_name, c.city
HAVING 
    COUNT(c.customer_id) > 300;
```

![alt text](https://github.com/Morfey29/sdb-12-04/blob/main/img/img1.png)

### Задание 2

Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

```sql
SELECT 
    COUNT(*) AS movies_longer_than_average
FROM 
    film
WHERE 
    length > (SELECT AVG(length) FROM film);
```

![alt text](https://github.com/Morfey29/sdb-12-04/blob/main/img/img2.png)

### Задание 3

Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.

```sql
SELECT 
    DATE_FORMAT(payment_date, '%M %Y') AS month_year
FROM 
    payment
GROUP BY 
    DATE_FORMAT(payment_date, '%M %Y'),
    YEAR(payment_date),
    MONTH(payment_date)
ORDER BY 
    SUM(amount) DESC
LIMIT 1;
```

![alt text](https://github.com/Morfey29/sdb-12-04/blob/main/img/img3.png)

## Дополнительные задания (со звёздочкой*)
Эти задания дополнительные, то есть не обязательные к выполнению, и никак не повлияют на получение вами зачёта по этому домашнему заданию. Вы можете их выполнить, если хотите глубже шире разобраться в материале.

### Задание 4*

Посчитайте количество продаж, выполненных каждым продавцом. Добавьте вычисляемую колонку «Премия». Если количество продаж превышает 8000, то значение в колонке будет «Да», иначе должно быть значение «Нет».

```sql
SELECT 
    s.staff_id,
    CONCAT(s.first_name, ' ', s.last_name) AS salesperson_name,
    COUNT(p.payment_id) AS total_sales,
    CASE 
        WHEN COUNT(p.payment_id) > 8000 THEN 'Yes'
        ELSE 'No'
    END AS bonus
FROM 
    staff s
INNER JOIN 
    payment p ON s.staff_id = p.staff_id
GROUP BY 
    s.staff_id, s.first_name, s.last_name
ORDER BY 
    total_sales DESC;
```

![alt text](https://github.com/Morfey29/sdb-12-04/blob/main/img/img4.png)

### Задание 5*

Найдите фильмы, которые ни разу не брали в аренду.

```sql
SELECT 
    f.film_id,
    f.title,
    f.description,
    f.release_year,
    f.rental_rate,
    CASE 
        WHEN i.inventory_id IS NULL THEN 'Not in inventory'
        ELSE 'In inventory but never rented'
    END AS status
FROM 
    film f
LEFT JOIN 
    inventory i ON f.film_id = i.film_id
LEFT JOIN 
    rental r ON i.inventory_id = r.inventory_id
WHERE 
    r.rental_id IS NULL
ORDER BY 
    f.title;
```

![alt text](https://github.com/Morfey29/sdb-12-04/blob/main/img/img5.png)