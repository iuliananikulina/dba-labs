# Лабораторная работа №10
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 1. Rollback: forward rollback

### 1.1. Симуляция плохой миграции
Создана миграция `V005__bad_migration.sql`, которая падает с ошибкой `column "manager_id" of relation "orders" contains null values`.

<img width="1146" height="729" alt="Снимок экрана — 1" src="https://github.com/user-attachments/assets/758ed48a-5864-4c5c-9532-24530340860a" />

### 1.2. Forward rollback
Создана миграция `V006__fix_manager_id.sql`, которая безопасно добавляет колонку. Неудачная `V005` отозвана (переименована в `.bak`). Выполнен `repair` и `migrate`. V006 успешно применена.

<img width="1090" height="735" alt="Снимок экрана — 2" src="https://github.com/user-attachments/assets/30c7b642-b644-46cd-b779-426851477a06" />


## 2. Zero-downtime паттерны

### 2.1. ADD NOT NULL (3 шага)
Создана миграция `V007__add_confirmed_at_safe.sql`, которая безопасно добавляет `confirmed_at` (без блокировки таблицы).

### 2.2. RENAME COLUMN (4 шага)
Создана миграция `V008__rename_customer_name.sql`, которая переименовывает `customers.name` в `full_name` (без блокировки таблицы).

Обе миграции применены успешно.

<img width="1121" height="771" alt="Снимок экрана — 3" src="https://github.com/user-attachments/assets/8513a15b-927f-4d3c-bce8-941ebb3e5b96" />


### 2.3. CREATE INDEX CONCURRENTLY
Создан индекс `idx_orders_total_amount` без блокировки записи. Проверено, что `indisvalid = t`.

<img width="683" height="222" alt="Снимок экрана — 4" src="https://github.com/user-attachments/assets/aa5380b1-5f40-4590-b852-11d1d783f8a0" />

## 3. Обслуживание базы

### 3.1. VACUUM FULL и REINDEX CONCURRENTLY
Выполнены `vacuumdb --full --analyze` и `reindexdb --concurrently`. Обе команды завершились успешно.

<img width="664" height="288" alt="Снимок экрана — 5" src="https://github.com/user-attachments/assets/3688098c-8406-4875-aba9-0ba18e7e74d5" />


### 3.2. Статус миграций и схема
Сохранены `final_flyway_status.txt` и `eshop_final_schema.sql`.

<img width="660" height="210" alt="Снимок экрана — 6" src="https://github.com/user-attachments/assets/9a385f8e-9f30-4b20-9813-56df97fc1427" />


## 4. Итоговая защита проекта

### 4.1. Отчет
Составлен `eshop_project_report.md` со всеми разделами.

<img width="1440" height="900" alt="Снимок экрана — 7" src="https://github.com/user-attachments/assets/edc91919-9ccf-4263-a527-8dc6711cabef" />


### 4.2. Вопросы для устной защиты

1. **Чем `pg_dump` отличается от `pg_basebackup`?** — `pg_dump` создает логическую копию (SQL-команды), `pg_basebackup` — физическую копию файлов кластера. Логическая используется для выборочного восстановления или переноса между версиями, физическая — для быстрого восстановления всего кластера.

2. **Что произойдёт, если `autovacuum` отключить на 1 неделю?** — Таблицы накопят мёртвые строки (dead tuples), что приведёт к bloat (раздуванию), замедлению запросов (Seq Scan читает больше страниц) и деградации статистики планировщика.

3. **Объясните MVCC: почему `DELETE` не сразу освобождает место?** — MVCC использует многоверсионность: `DELETE` только помечает строку как мёртвую (xmax = текущий XID), оставляя её на диске для других транзакций. Очистка выполняется позже через `VACUUM`.

4. **В чём разница между Seq Scan и Index Scan?** — Seq Scan читает всю таблицу последовательно (оптимален для больших выборок), Index Scan использует дерево индекса для точечного поиска (оптимален для малых выборок).

5. **Что такое `pg_hba.conf`?** — Файл аутентификации клиентов PostgreSQL, определяющий, какие пользователи могут подключаться к каким базам с каких адресов и каким методом аутентификации (trust, md5, scram-sha-256). Правила обрабатываются сверху вниз, первое совпадение применяется.

6. **Почему `flyway clean` отключён в production?** — `flyway clean` удаляет все объекты схемы без подтверждения. В production это может привести к случайной потере данных. Параметр `cleanDisabled = true` блокирует эту команду.

7. **Что такое WAL?** — Write-Ahead Log — журнал предзаписи, куда все изменения записываются до записи в файлы таблиц. Обеспечивает целостность при сбоях и используется для PITR.

8. **Почему `ADD COLUMN NOT NULL DEFAULT` могло заблокировать таблицу в PG 10?** — В PostgreSQL до версии 11 добавление колонки с `NOT NULL DEFAULT` переписывало все строки таблицы (требовало `ACCESS EXCLUSIVE`). С PG 11 константный default хранится в метаданных и не требует перезаписи.

9. **Какие события аудирует pgAudit в вашей конфигурации?** — В нашей конфигурации `pgaudit.log = 'write,ddl,role'`. Аудируются операции записи (INSERT, UPDATE, DELETE), изменения структуры (CREATE, ALTER, DROP) и действия с ролями.

10. **Что такое PITR? В каком сценарии он нужен?** — Point-in-Time Recovery — восстановление базы на конкретный момент времени. Нужен при логических ошибках (случайный DROP TABLE, неверный UPDATE), когда нужно откатить только часть изменений.
