# Лабораторная работа №5
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 1. Мониторинг активности (pg_stat_activity)
Выполнен обзор соединений через `pg_stat_activity`. Показано, что клиентских сессий нет (кроме нашей), а фоновые процессы (checkpointer, autovacuum) работают в состоянии `idle`.
<img width="581" height="349" alt="Снимок экрана — 1" src="https://github.com/user-attachments/assets/2864f105-ac09-488e-b08f-1e1602bd0bd9" />


## 2. Симуляция блокировки
Создана ситуация с блокировкой: первая транзакция обновила строку и не завершилась, вторая — ждет. Найдены `blocked_pid` и `blocker_pid` через `pg_blocking_pids()`.

<img width="581" height="745" alt="Снимок экрана — 2" src="https://github.com/user-attachments/assets/bafdf6ee-9c9b-4020-a642-3812d7c156ba" />


Показано, что `pg_cancel_backend` не снимает блокировку, если блокировщик в `idle in transaction`. Блокировка снята через `ROLLBACK`.

<img width="583" height="343" alt="Снимок экрана — 3" src="https://github.com/user-attachments/assets/33d9c3aa-cb0a-42fd-b501-f9fdf2a2119c" />


## 3. Статистика таблиц и мёртвые строки
Созданы мёртвые строки в таблице `products` (dead_pct = 95.2%). Запущен `VACUUM ANALYZE`, который убрал мёртвые строки (n_dead_tup = 0), но размер таблицы не изменился (8192 bytes). `VACUUM FULL` также не уменьшил размер.

<img width="580" height="695" alt="Снимок экрана — 4" src="https://github.com/user-attachments/assets/05385e56-e5f0-4713-8739-c360fc2ab443" />
<img width="584" height="376" alt="Снимок экрана — 5" src="https://github.com/user-attachments/assets/70381499-fcd6-4e57-b9aa-726e02251b0c" />

## 4. Неиспользуемые индексы и кэш
Показан список индексов (все имеют idx_scan = 0, что нормально для новой базы). Cache hit ratio = 99.97%, что выше нормы (99%).

<img width="581" height="373" alt="Снимок экрана — 6" src="https://github.com/user-attachments/assets/5da3d823-150e-4efc-a72f-70fce9d9cee7" />
<img width="582" height="377" alt="Снимок экрана — 7" src="https://github.com/user-attachments/assets/31389660-76b5-4ed7-ac3f-cffc3079aee6" />

## 5. Настройка журналирования
Настроены параметры: log_min_duration_statement = 500ms, log_lock_waits = on. Создан «медленный» запрос через pg_sleep(0.7) и найден в логе.

<img width="585" height="710" alt="Снимок экрана — 8" src="https://github.com/user-attachments/assets/9e2a517b-2b4c-4be6-aa9b-00f4ac414864" />
<img width="582" height="288" alt="Снимок экрана — 9" src="https://github.com/user-attachments/assets/dac7ddd5-b9f0-459e-9b06-aaa3ee700251" />


## 6. Отчёт о состоянии БД
Составлен и сохранён отчет (`db_health_report.md`). В нём отражены соединения, cache hit ratio, мёртвые строки и результаты эксперимента с VACUUM.

<img width="966" height="752" alt="Снимок экрана — 10" src="https://github.com/user-attachments/assets/7389ff78-d3d6-4454-9dff-911b61ca1ea8" />


## 7. Просмотр статистики в DBeaver
Для наглядности проверено состояние таблиц в графическом интерфейсе DBeaver.

<img width="229" height="669" alt="Снимок экрана — 11" src="https://github.com/user-attachments/assets/0c077528-acde-4d38-be7a-bd11e5b7b0ea" />


Статистика мёртвых строк, полученная через DBeaver:

<img width="1440" height="900" alt="Снимок экрана — 12" src="https://github.com/user-attachments/assets/cf0950a9-b597-40dd-b62d-1211329de2fd" />

---

## 8. Заполненный шаблон отчёта о здоровье БД (`lab_05_db_health_report.md`)

# Отчёт о здоровье БД eshop

## 1. Подключения

```sql
SELECT count(*) AS total_connections,
       count(*) FILTER (WHERE state = 'active') AS active,
       count(*) FILTER (WHERE state = 'idle') AS idle,
       count(*) FILTER (WHERE state = 'idle in transaction') AS idle_in_tx
FROM pg_stat_activity;
```

| Метрика | Значение |
|---------|----------|
| Всего подключений | 8 |
| Активные | 1 |
| Idle | 7 |
| Idle in transaction | 0 |

## 2. Кэш

```sql
SELECT sum(heap_blks_read) AS heap_read,
       sum(heap_blks_hit)  AS heap_hit,
       sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read))::real AS ratio
FROM pg_statio_user_tables;
```

| Метрика | Значение |
|---------|----------|
| heap_read | 0 |
| heap_hit | 1700 |
| Cache hit ratio | 0.9997 (99.97 %) |

## 3. Dead tuples

| Таблица | dead_tuples | n_dead_tup (pg_stat) |
|---------|-------------|---------------------|
| customers | 0 | 0 |
| products | 0 (после VACUUM) | 0 |
| orders | 0 | 0 |
| order_items | 0 | 0 |

## 4. Эксперимент VACUUM (таблица products)

| Шаг | size | dead_tuples | n_dead_tup |
|-----|------|-------------|------------|
| До UPDATE | 8192 bytes | 0 | 0 |
| После UPDATE 100 строк | 8192 bytes | 20 (dead_pct = 95.2 %) | 20 |
| После VACUUM ANALYZE | 8192 bytes | 0 | 0 |
| После VACUUM FULL | 8192 bytes | 0 | 0 |

**Вывод:** UPDATE создаёт мёртвые версии строк, из-за чего `dead_pct` вырос до 95.2 %. `VACUUM ANALYZE` пометил место как свободное и обнулил `n_dead_tup`, но размер файла не изменился (8192 bytes), так как таблица маленькая и свободное место переиспользуется. `VACUUM FULL` также не уменьшил размер — таблица не раздута.

## 5. Неиспользуемые индексы

```sql
SELECT indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0;
```

| Индекс | idx_scan |
|--------|----------|
| customers_pkey | 0 |
| products_pkey | 0 |
| orders_pkey | 0 |
| order_items_pkey | 0 |
| orders_customer_id_idx | 0 |
| order_items_order_id_idx | 0 |

Количество неиспользуемых индексов: 6 (нормально для новой учебной базы, статистика ещё не накоплена).

## 6. Журналирование

| Параметр | Значение |
|----------|----------|
| log_min_duration_statement | 500 |
| log_statement | none |
| log_line_prefix | %t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h |

Медленных запросов (>= 500ms): 1 (`SELECT pg_sleep(0.7), count(*) FROM orders;` найден в логе).

## 7. Выводы и рекомендации

1. Cache hit ratio = 99.97 % — выше порога 99 %, память настроена достаточно.
2. Мёртвые строки после `VACUUM ANALYZE` обнулились; размер таблицы не изменился, так как таблица маленькая и место переиспользуется — это нормально.
3. Все индексы имеют `idx_scan = 0` из-за свежей статистики; на production решение о ненужных индексах принимать по статистике за несколько недель.
4. Журналирование настроено: `log_min_duration_statement = 500ms`, `log_lock_waits = on`; медленный запрос `pg_sleep(0.7)` найден в логе.
5. Рекомендуется периодически проверять `pg_stat_user_tables` на рост `dead_pct` и своевременно запускать `VACUUM`.
