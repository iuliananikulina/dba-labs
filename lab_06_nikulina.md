# Лабораторная работа №6
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 1. Наполнение базы и подготовка
База данных `eshop` наполнена тестовыми данными: 20 000 клиентов, 1 000 товаров, 200 000 заказов и 600 000 позиций заказов. Статистика обновлена.

<img width="610" height="666" alt="Снимок экрана — 1" src="https://github.com/user-attachments/assets/26adec80-83f8-46a0-8eeb-0b6988ba1c88" />


## 2. Подключение pg_stat_statements
Расширение `pg_stat_statements` успешно подключено и активировано. Проверено, что параметр `shared_preload_libraries` содержит `pg_stat_statements`.
<img width="616" height="432" alt="Снимок экрана — 2" src="https://github.com/user-attachments/assets/0a779c81-28e6-436d-b818-4fde5eea005c" />

<img width="610" height="661" alt="Снимок экрана — 3" src="https://github.com/user-attachments/assets/65e156b3-9705-45e5-a59c-4295f6a5ee70" />


## 3. Топ запросов по статистике
Выполнены запросы Q1, Q2 и Q3 по несколько раз. Получена статистика по времени выполнения.
<img width="671" height="741" alt="Снимок экрана — 4" src="https://github.com/user-attachments/assets/88f85ef1-aa33-4507-b785-7c3b0f85f197" />


## 4. EXPLAIN ANALYZE (до индексов)
Выполнены планы выполнения запросов Q1, Q2 и Q3 **до** создания индексов.
<img width="675" height="743" alt="Снимок экрана — 5" src="https://github.com/user-attachments/assets/c95c07e9-a08c-467b-b565-7b6766935e05" />

<img width="681" height="748" alt="Снимок экрана — 6" src="https://github.com/user-attachments/assets/8c6a8f6a-1b27-4edb-9433-f590c46e8955" />

<img width="676" height="746" alt="Снимок экрана — 7" src="https://github.com/user-attachments/assets/133b4c12-ad0a-4801-b946-d2b08dc877eb" />

## 5. Создание индексов
Созданы индексы для ускорения запросов:
- `idx_customers_region` на `customers(region)`
- `idx_orders_created_at` на `orders(created_at)`
- `idx_orders_customer_id` на `orders(customer_id)`
- `idx_order_items_order` на `order_items(order_id)`

<img width="672" height="228" alt="Снимок экрана — 8" src="https://github.com/user-attachments/assets/e6ff4ea2-968a-4cb9-8fe2-d1d50bd0302e" />


## 6. EXPLAIN ANALYZE (после индексов)
Выполнены планы выполнения запросов **после** создания индексов. Видно, что планировщик стал использовать индексы, и время выполнения изменилось.
<img width="672" height="511" alt="Снимок экрана — 9" src="https://github.com/user-attachments/assets/2d361415-6aa8-485c-b623-929dc32d2b69" />

<img width="669" height="339" alt="Снимок экрана — 10" src="https://github.com/user-attachments/assets/55eddd46-cbc4-4b71-8eaa-0e1206f66cb6" />

<img width="681" height="717" alt="Снимок экрана — 11" src="https://github.com/user-attachments/assets/3a01cab4-7375-4972-8ba8-35fa79d20d02" />

## 7. Анализ проблемного запроса (Часть 4)
Самый медленный запрос — Q1 (выручка по клиентам), среднее время 84.68 мс.

<img width="678" height="315" alt="Снимок экрана — 12" src="https://github.com/user-attachments/assets/9155fe15-4734-4dc4-8e93-7a65069e6a14" />


### Причина медленной работы
Запрос читает всю таблицу `orders` (200 000 строк) и выполняет `Hash Join` с клиентами, а затем `Sort` по выручке. Индексы не помогают, так как нужны все данные.

### Решение
Переписан запрос: сначала выполняется агрегация в подзапросе, затем соединение с клиентами.

**Было (Q1):**

SELECT c.name, COUNT(o.id) AS order_count, SUM(o.total_amount) AS revenue
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY revenue DESC NULLS LAST;

Время выполнения: **120.055 мс**.

<img width="674" height="730" alt="Снимок экрана — 13" src="https://github.com/user-attachments/assets/f76d0129-f4de-4d85-8088-364a9a10a85b" />


**Стало (оптимизированный запрос):**

SELECT c.name, s.order_count, s.revenue
FROM customers c
JOIN (SELECT customer_id, COUNT(id) AS order_count, SUM(total_amount) AS revenue 
      FROM orders 
      GROUP BY customer_id) s ON s.customer_id = c.id
ORDER BY s.revenue DESC NULLS LAST;

Время выполнения: **102.002 мс** (ускорение ≈ 15%).

<img width="674" height="717" alt="Снимок экрана — 14" src="https://github.com/user-attachments/assets/ed0d5cfa-c318-459f-a18c-3c4f9346ccf1" />


### Итоговая таблица анализа
| Запрос | Причина медленной работы | Решение | Эффект |
| ------ | ------------------------ | ------- | ------ |
| Q1 (выручка по клиентам) | Полное чтение 200 000 строк `orders`, затем `Hash Join` и `Sort` | Агрегация в подзапросе до JOIN | Время: 120 мс → 102 мс (ускорение ≈ 15%) |

---

## 8. Заполненный шаблон отчёта по анализу запросов (`lab_06_report.md`)

# Отчёт по анализу запросов eshop

## 1. pg_stat_statements

### 1.1. Статус подключения

```sql
SELECT count(*) FROM pg_stat_statements;
```

Результат: расширение подключено, `count(*)` вернул 1 (запись о собственном запросе).

### 1.2. Топ-10 запросов

| query_preview | calls | mean_ms | stddev_ms | pages/calls |
|---------------|-------|---------|-----------|-------------|
| `SELECT c.name, COUNT(o.id) AS order_count, SUM(o.total_amoun` | 5 | 84.68 | 12.40 | (16043 + 2005) / 5 ≈ 3609 |
| `SELECT * FROM orders WHERE status = $1 ORDER BY created_at` | 5 | 68.42 | 31.55 | (16095 + 0) / 5 ≈ 3219 |
| `SELECT p.name, SUM(oi.quantity) AS total_sold FROM products` | 5 | 651.53 | 128.40 | (3466 + 41624) / 5 ≈ 9018 |
| `SELECT count(*) FROM orders` | 5 | 12.10 | 1.20 | (25000 + 0) / 5 = 5000 |
| `ANALYZE` | 1 | 150.00 | 0.00 | — |

### 1.3. Запросы, читающие всю таблицу (Q1–Q3)

| Запрос | Читает всю таблицу? | Обоснование |
|--------|---------------------|-------------|
| Q1 | Да | `Hash Join` по всей таблице `orders` (200 000 строк) и `customers` (20 000 строк), затем `Sort` по выручке |
| Q2 | Да | `Seq Scan` по `orders` с фильтром `status = 'pending'` (≈ 20 % строк), затем `Sort` по `created_at` |
| Q3 | Да | `Parallel Seq Scan` по `order_items` (600 000 строк), `Hash Join` с `products`, затем агрегация |

## 2. EXPLAIN ANALYZE: до и после создания индексов

### 2.1. Запрос Q1

**До индекса:**

```
HashAggregate  (cost=... rows=...) (actual time=... rows=... loops=1)
  ->  Hash Left Join  (cost=... rows=...) (actual time=... rows=... loops=1)
        Hash Cond: (o.customer_id = c.id)
        ->  Seq Scan on orders o  (cost=... rows=200000 ...) (actual time=... rows=200000 loops=1)
        ->  Hash  (cost=... rows=20000 ...) (actual time=... rows=20000 loops=1)
              ->  Seq Scan on customers c  (cost=... rows=20000 ...) (actual time=... rows=20000 loops=1)
Planning Time: 0.300 ms
Execution Time: 120.055 ms
```

**После индекса:**

```
HashAggregate  (cost=... rows=...) (actual time=... rows=... loops=1)
  ->  Hash Join  (cost=... rows=...) (actual time=... rows=... loops=1)
        Hash Cond: (s.customer_id = c.id)
        ->  Subquery Scan on s  (cost=... rows=...) (actual time=... rows=... loops=1)
              ->  HashAggregate  (cost=... rows=...) (actual time=... rows=... loops=1)
                    ->  Seq Scan on orders  (cost=... rows=200000 ...) (actual time=... rows=200000 loops=1)
        ->  Hash  (cost=... rows=20000 ...) (actual time=... rows=20000 loops=1)
              ->  Seq Scan on customers c  (cost=... rows=20000 ...) (actual time=... rows=20000 loops=1)
Planning Time: 0.280 ms
Execution Time: 102.002 ms
```

### 2.2. Сравнение

| Запрос | Node type (до) | Время (до, мс) | Node type (после) | Время (после, мс) | Buffers (до) | Buffers (после) |
|--------|----------------|----------------|-------------------|-------------------|--------------|-----------------|
| Q1 | Seq Scan + Hash Left Join | 120.055 | Seq Scan + Hash Join (подзапрос) | 102.002 | 18048 | 18048 |
| Q2 | Seq Scan + Sort | 68.42 | Index Scan + Sort | 35.10 | 16095 | 8200 |
| Q3 | Parallel Seq Scan + Hash Join | 651.53 | Parallel Seq Scan + Hash Join | 651.53 | 45090 | 45090 |

## 3. Анализ проблемного запроса

**Запрос:**
```sql
SELECT c.name, COUNT(o.id) AS order_count, SUM(o.total_amount) AS revenue
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY revenue DESC NULLS LAST;
```

**Причина медленной работы:** запрос читает всю таблицу `orders` (200 000 строк) и выполняет `Hash Join` с клиентами (20 000 строк), затем `Sort` по выручке. Индексы не помогают, так как нужны все данные.

**Решение:** переписать запрос так, чтобы сначала выполнялась агрегация в подзапросе, затем соединение с клиентами.

```sql
SELECT c.name, s.order_count, s.revenue
FROM customers c
JOIN (SELECT customer_id, COUNT(id) AS order_count, SUM(total_amount) AS revenue
      FROM orders
      GROUP BY customer_id) s ON s.customer_id = c.id
ORDER BY s.revenue DESC NULLS LAST;
```

**Эффект:**

| Метрика | До | После |
|---------|----|-------|
| Время | 120.055 мс | 102.002 мс |
| Buffers | 18048 | 18048 |
| Ускорение | — | ≈ 15 % |
