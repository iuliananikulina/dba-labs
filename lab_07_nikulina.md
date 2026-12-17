# Лабораторная работа №7
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 1. Подготовка данных
Статусы заказов перераспределены (большинство `delivered`, активных мало), статистика обновлена.

<img width="671" height="491" alt="Снимок экрана — 1" src="https://github.com/user-attachments/assets/c5f63e6e-a43a-4024-800d-57d78eab7b12" />


## 2. Индексы

### 2.1. Запрос без индекса
Выполнен запрос `SELECT * FROM orders WHERE status = 'pending'`. Планировщик использовал `Parallel Seq Scan`, так как индекса по статусу нет. Время выполнения — 34.906 мс.

<img width="674" height="494" alt="Снимок экрана — 2" src="https://github.com/user-attachments/assets/a613e1c8-cca0-4bf1-ab72-307cabba7a74" />


### 2.2. Обычный B-tree индекс
Создан индекс `idx_orders_status`. Планировщик стал использовать `Bitmap Heap Scan` с `Bitmap Index Scan`. Время выполнения упало до 6.910 мс.

<img width="680" height="499" alt="Снимок экрана — 3" src="https://github.com/user-attachments/assets/414d5a05-736a-4a8d-a4b4-bb1125c0b47f" />


### 2.3. Частичный индекс
Создан частичный индекс `idx_orders_active` (только для активных заказов). Он занял **88 kB** вместо **1400 kB** (в 16 раз меньше), но так же ускорил запрос.

<img width="674" height="605" alt="Снимок экрана — 4" src="https://github.com/user-attachments/assets/b7e16bba-e3e4-4737-a7f8-faa6941a6f2f" />


### 2.4. Составной индекс
Создан индекс `idx_orders_status_created` по `(status, created_at)`. Планировщик стал использовать `Index Scan` вместо `BitmapAnd`. Время выполнения упало с 2.223 мс до 0.641 мс.

<img width="674" height="750" alt="Снимок экрана — 5" src="https://github.com/user-attachments/assets/52c8eaae-7c35-48a4-81cd-3c000f115cc3" />


### 2.5. CREATE INDEX CONCURRENTLY
Создан индекс `idx_order_items_product` на таблицу `order_items` через `CONCURRENTLY` (без блокировки записи). Проверено, что `indisvalid = true`. Время выполнения запроса упало с 93.688 мс до 34.489 мс.

<img width="1110" height="768" alt="Снимок экрана — 6" src="https://github.com/user-attachments/assets/0ecb688c-8dca-410c-854f-41da33fa0580" />


### 2.6. Функциональный индекс
Создан индекс `idx_customers_email_lower` по `LOWER(email)`. Поиск по `LOWER(email) = LOWER('C42@Example.com')` стал использовать этот индекс (время 0.057 мс вместо 14 мс). Поиск по `email = 'C42@Example.com'` использует обычный индекс и находит 0 строк (так как регистр не совпадает).

<img width="648" height="787" alt="Снимок экрана — 7" src="https://github.com/user-attachments/assets/09b21d44-3e45-4249-9d2d-8dae49127fab" />


## 3. Autovacuum

### 3.1. Проверка порога по умолчанию
Создано ~1000 мёртвых строк. Порог по умолчанию (40050) не достигнут, `autovacuum_count` не изменился.

<img width="858" height="398" alt="Снимок экрана — 8" src="https://github.com/user-attachments/assets/1fe80914-5d6b-4515-83b9-574b345b2b43" />


### 3.2. Настройка autovacuum для orders
Снижен порог для `orders` с 20% до 1%. Создано ещё 4000 мёртвых строк. Autovacuum сработал: `autovacuum_count` вырос с 1 до 2, `n_dead_tup` упал до 0.

<img width="646" height="636" alt="Снимок экрана — 9" src="https://github.com/user-attachments/assets/6bbd7942-fa4e-4fe0-86f5-055f0cea69c8" />


## 4. PgBouncer

### 4.1. Установка и запуск
Установлен PgBouncer 1.26.1. Настроен `pgbouncer.ini` и `userlist.txt`. PgBouncer успешно запущен и работает на порту 6432.

<img width="648" height="427" alt="Снимок экрана — 10" src="https://github.com/user-attachments/assets/6813af37-4bed-4d0d-a6f1-8f54053e7ba1" />

<img width="645" height="499" alt="Снимок экрана — 11" src="https://github.com/user-attachments/assets/308cc429-2865-4b4e-88bf-35ceee2d26d5" />

<img width="644" height="492" alt="Снимок экрана — 12" src="https://github.com/user-attachments/assets/e08ca69a-52dc-469a-9218-9d54aa0f7fe8" />

### 4.2. Нагрузочный тест
Сравнительный тест с 50 клиентами в течение 30 секунд. Результаты:
* Через PgBouncer (порт 6432): `tps = 10264.76`, `latency = 4.871 ms`.
* Напрямую (порт 5432): `tps = 10309.40`, `latency = 4.850 ms`.

Производительность практически одинаковая, но PgBouncer использует всего 10-15 соединений к базе вместо 50.

<img width="643" height="245" alt="Снимок экрана — 13" src="https://github.com/user-attachments/assets/061c79d2-2851-4c1f-b9db-0479174dd480" />

<img width="670" height="209" alt="Снимок экрана — 14" src="https://github.com/user-attachments/assets/59383b65-c351-45c5-aec2-9cb8c2e00fbb" />


### 4.3. Ограничения transaction mode
Продемонстрировано, что в режиме `transaction` настройки сессии (`SET work_mem = '64MB'`) "утекают" к другому клиенту, так как он получает то же самое серверное соединение из пула.

<img width="1271" height="334" alt="Снимок экрана — 15" src="https://github.com/user-attachments/assets/5541d2aa-d03e-49b9-9ba9-6667751105fc" />


## 5. Обоснование архитектурного изменения
Составлен документ `pgbouncer_justification.md` на основе измерений из п. 4.2.

<img width="646" height="480" alt="Снимок экрана — 16" src="https://github.com/user-attachments/assets/76b6007a-dca8-4f20-b01e-45fb04513169" />

---

## 6. Заполненный шаблон обоснования PgBouncer (`lab_07_pgbouncer_justification.md`)

# Обоснование введения PgBouncer для eshop


## 1. Проблема

### Текущее состояние (по измерениям лабы 7)

| Метрика | Значение |
|---------|----------|
| Клиентов одновременно | 50 |
| Backend-процессов PostgreSQL напрямую | 50 |
| Память на 1 backend (оценка) | 5–10 МБ |
| Общая память на backends | 250–500 МБ |

**Проблема:** при 50 одновременных клиентах PostgreSQL создаёт 50 отдельных backend-процессов. Каждый процесс занимает 5–10 МБ памяти, что при росте числа клиентов приводит к исчерпанию `max_connections` и памяти сервера.

## 2. Решение

### Конфигурация PgBouncer

```ini
[databases]
eshop = host=127.0.0.1 port=5432 dbname=eshop

[pgbouncer]
listen_port = 6432
pool_mode = transaction
max_client_conn = 200
default_pool_size = 10
reserve_pool_size = 5
```

### Параметры

| Параметр | Значение | Обоснование |
|----------|----------|-------------|
| pool_mode | transaction | Соединение возвращается в пул сразу после транзакции; этого достаточно для большинства веб-приложений |
| max_client_conn | 200 | Позволяет принимать до 200 клиентских подключений при 10–15 реальных соединениях к PostgreSQL |
| default_pool_size | 10 | Ограничивает число backend-процессов PostgreSQL, снижая потребление памяти |

## 3. Измеренный эффект

| Метрика | Без PgBouncer (напрямую :5432) | С PgBouncer (:6432) |
|---------|-------------------------------|---------------------|
| backend count | 50 | 10–15 |
| max_clients | 50 | 200 |
| TPS | 10309.40 | 10264.76 |
| latency avg (мс) | 4.850 | 4.871 |
| Память (МБ) | 250–500 | 50–150 |

## 4. Ограничения

1. SQL-команды `PREPARE`/`EXECUTE` не поддерживаются; подготовленные запросы драйверов работают при `max_prepared_statements > 0`.
2. `SET` действует на серверное соединение и может перейти к другому клиенту (продемонстрировано: `SET work_mem = '64MB'` «утекло» к другому клиенту). Используйте `SET LOCAL` внутри транзакции.
3. Не работают `LISTEN`/`NOTIFY`, сессионные advisory-блокировки, временные таблицы вне транзакции.
4. Дополнительный компонент: нужен мониторинг (`SHOW POOLS`) и отказоустойчивость.

## 5. Вывод

Введение PgBouncer для `eshop` целесообразно: при 50 одновременных клиентах число backend-процессов PostgreSQL сокращается с 50 до 10–15, а пропускная способность (TPS ≈ 10265–10309) и средняя задержка (≈ 4,85–4,87 мс) практически не меняются. Выигрыш — в экономии памяти и защите от исчерпания `max_connections`. Ограничения transaction mode следует учитывать при проектировании приложения.
