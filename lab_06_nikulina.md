# Лабораторная работа №6
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 1. Наполнение базы и подготовка
База данных `eshop` наполнена тестовыми данными: 20 000 клиентов, 1 000 товаров, 200 000 заказов и 600 000 позиций заказов. Статистика обновлена.

<img width="610" height="666" alt="Снимок экрана — 1" src="https://github.com/user-attachments/assets/ac6700d3-0e7c-49a7-9d78-39afe767695f" />


## 2. Подключение pg_stat_statements
Расширение `pg_stat_statements` успешно подключено и активировано. Проверено, что параметр `shared_preload_libraries` содержит `pg_stat_statements`.

<img width="616" height="432" alt="Снимок экрана — 2" src="https://github.com/user-attachments/assets/d801ad0c-5d2b-4a4c-8ce8-fc2472ca2e0c" />

<img width="610" height="661" alt="Снимок экрана — 3" src="https://github.com/user-attachments/assets/8025e353-bfd2-4aab-90ca-32902de8e283" />

## 3. Топ запросов по статистике
Выполнены запросы Q1, Q2 и Q3 по несколько раз. Получена статистика по времени выполнения.

<img width="671" height="741" alt="Снимок экрана — 4" src="https://github.com/user-attachments/assets/12bbe573-21c1-411b-bf5d-7022e0d5344c" />


## 4. EXPLAIN ANALYZE (до индексов)
Выполнены планы выполнения запросов Q1, Q2 и Q3 **до** создания индексов.

<img width="675" height="743" alt="Снимок экрана — 5" src="https://github.com/user-attachments/assets/d8032272-c9d0-42eb-9313-9c89f2db7598" />

<img width="681" height="748" alt="Снимок экрана — 6" src="https://github.com/user-attachments/assets/b0b00385-90fd-4027-aa27-4ac1dff51a25" />

<img width="676" height="746" alt="Снимок экрана — 7" src="https://github.com/user-attachments/assets/b2ae75cb-756c-4927-86c9-0b3ae2dc9064" />

## 5. Создание индексов
Созданы индексы для ускорения запросов:
- `idx_customers_region` на `customers(region)`
- `idx_orders_created_at` на `orders(created_at)`
- `idx_orders_customer_id` на `orders(customer_id)`
- `idx_order_items_order` на `order_items(order_id)`

<img width="672" height="228" alt="Снимок экрана — 8" src="https://github.com/user-attachments/assets/faabe862-e7d9-49a4-9c96-c8728a8aa6ac" />


## 6. EXPLAIN ANALYZE (после индексов)
Выполнены планы выполнения запросов **после** создания индексов. Видно, что планировщик стал использовать индексы, и время выполнения изменилось.

<img width="672" height="511" alt="Снимок экрана — 9" src="https://github.com/user-attachments/assets/658ccd4c-2b07-40a7-adc4-5abf50be12a6" />

<img width="669" height="339" alt="Снимок экрана — 10" src="https://github.com/user-attachments/assets/b9d93fee-ad86-4d8f-bdc1-4cb246024dde" />

<img width="681" height="717" alt="Снимок экрана — 11" src="https://github.com/user-attachments/assets/370abdb1-d94e-4b28-ab5f-7bc10bbde15c" />

## 7. Анализ проблемного запроса (Часть 4)
Самый медленный запрос — Q1 (выручка по клиентам), среднее время 84.68 мс.

<img width="678" height="315" alt="Снимок экрана — 12" src="https://github.com/user-attachments/assets/2c6e7a2d-c3c3-484f-b7ab-2047af341541" />


### Причина медленной работы
Запрос читает всю таблицу `orders` (200 000 строк) и выполняет `Hash Join` с клиентами, а затем `Sort` по выручке. Индексы не помогают, так как нужны все данные.

### Решение
Переписан запрос: сначала выполняется агрегация в подзапросе, затем соединение с клиентами.

**Было (Q1):**
```sql
SELECT c.name, COUNT(o.id) AS order_count, SUM(o.total_amount) AS revenue
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY revenue DESC NULLS LAST;
Время выполнения: 120.055 мс.

<img width="674" height="730" alt="Снимок экрана — 13" src="https://github.com/user-attachments/assets/7882ddaf-5ba0-4244-b6d7-60d07a84283d" />


Стало (оптимизированный запрос):
SELECT c.name, s.order_count, s.revenue
FROM customers c
JOIN (SELECT customer_id, COUNT(id) AS order_count, SUM(total_amount) AS revenue 
      FROM orders 
      GROUP BY customer_id) s ON s.customer_id = c.id
ORDER BY s.revenue DESC NULLS LAST;
Время выполнения: 102.002 мс (ускорение ≈ 15%).

<img width="674" height="717" alt="Снимок экрана — 14" src="https://github.com/user-attachments/assets/5ffe9e61-2302-44a4-8ad2-03f5f2708fcf" />

### Итоговая таблица анализа

| Запрос | Причина медленной работы | Решение | Эффект |
| ------ | ------------------------ | ------- | ------ |
| Q1 (выручка по клиентам) | Полное чтение 200 000 строк `orders`, затем `Hash Join` и `Sort` | Агрегация в подзапросе до JOIN | Время: 120 мс → 102 мс (ускорение ≈ 15%) |
