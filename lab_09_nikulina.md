# Лабораторная работа №9
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 1. Установка и настройка Flyway

### 1.1. Установка Flyway CLI
Flyway установлен через Homebrew. Версия: 13.13.0.

<img width="646" height="375" alt="Снимок экрана — 1" src="https://github.com/user-attachments/assets/d946c0de-228d-4358-b950-090b7260f64d" />


### 1.2. Структура проекта и flyway.toml
Создана структура проекта `eshop-migrations` с папкой `migrations` и файлом конфигурации `flyway.toml`.

<img width="650" height="746" alt="Снимок экрана — 2" src="https://github.com/user-attachments/assets/2e870f5c-717e-4947-90d1-c92ccc9c8e92" />


## 2. Baseline: фиксация существующей схемы
Выполнен `flyway baseline` с версией 1. В таблице `flyway_schema_history` появилась запись `BASELINE`.

<img width="1333" height="252" alt="Снимок экрана — 3" src="https://github.com/user-attachments/assets/eca019c1-ffae-40b9-b859-fb4711234839" />


### 2.2. Первая миграция: V002 (категории товаров)
Создан файл `V002__add_products_category.sql`. Flyway увидел его как `Pending`.

<img width="1119" height="316" alt="Снимок экрана — 4" src="https://github.com/user-attachments/assets/4a609be7-2e4b-488d-b694-c2eb3754cfb3" />


Миграция применена успешно. Данные заполнились.

<img width="862" height="558" alt="Снимок экрана — 5" src="https://github.com/user-attachments/assets/2136e213-0e67-44ef-9c0a-1e201d812ef6" />

### 2.3. Вторая миграция: V003 (промокоды)
Создан файл `V003__create_promo_codes.sql`. Миграция применена успешно (`Success`).

<img width="709" height="555" alt="Снимок экрана — 6" src="https://github.com/user-attachments/assets/4e368634-14a6-486a-99da-316dfde85186" />


## 3. Специальные ситуации

### 3.1. Repeatable-миграция (R__): представление
Создан файл `R__orders_summary_view.sql`. Представление `orders_summary` создано и работает.

<img width="704" height="560" alt="Снимок экрана — 7" src="https://github.com/user-attachments/assets/3352b678-b5d6-441a-9893-2e5299d06cba" />


### 3.2. Validate: проверка контрольных сумм
Проверено, что `validate` проходит. После изменения файла `V002` появилась ошибка `checksum mismatch`.

<img width="716" height="569" alt="Снимок экрана — 8" src="https://github.com/user-attachments/assets/c69da5eb-5bea-447d-ba7c-1a1298325b45" />


После возврата файла в исходное состояние `validate` снова проходит.

<img width="701" height="226" alt="Снимок экрана — 9" src="https://github.com/user-attachments/assets/b353faea-806f-448f-b013-278c803c2164" />


## 4. Migration Plan и Runbook

### 4.1. Migration Plan
Составлен и сохранён файл `migration_plan_V003.md` с планом миграции V003.

<img width="1440" height="900" alt="Снимок экрана — 10" src="https://github.com/user-attachments/assets/d63b00a2-e92a-4cdd-ada3-7661e6b42b3b" />


### 4.2. Runbook деплоя
Составлен и сохранён файл `runbook_V003.md` с пошаговой инструкцией деплоя.

<img width="701" height="436" alt="Снимок экрана — 11" src="https://github.com/user-attachments/assets/263c7e77-0ffc-451b-8190-aea4ada0543b" />


## 5. Самостоятельное задание
Создана миграция `V004__add_customer_loyalty_points.sql`, которая добавляет колонку `loyalty_points` в таблицу `customers`. Миграция применена успешно, колонка добавлена.

<img width="699" height="432" alt="Снимок экрана — 12" src="https://github.com/user-attachments/assets/590d3c52-10d2-4a6b-a421-9f1a66694f3a" />

### Ответы на вопросы:

1. **Уровень защищённости ПДн для eshop (ФИО + email + телефон):** 3-й уровень защищённости (УЗ-3). Организационные меры: назначение ответственного за обработку ПДн, подписание согласий с пользователями, ограничение доступа сотрудников, обучение персонала, ведение журналов аудита, шифрование данных при передаче (TLS) и хранении (pgcrypto).

2. **Что делать, если ключ шифрования скомпрометирован:** Немедленно сменить ключ: расшифровать данные старым ключом, зашифровать новым, обновить ключ в Vault/HSM. Провести аудит доступа к данным, уведомить службу ИБ и, при необходимости, субъектов ПДн в соответствии с 152-ФЗ.

3. **Почему имя файла `V004_add_customer.sql` (одно подчёркивание) является ошибкой:** По умолчанию Flyway разделяет версию и описание **двумя** подчёркиваниями: `V004__add_customer.sql`. Файл с одним подчёркиванием не соответствует шаблону и может быть проигнорирован или вызвать ошибку проверки имени — в зависимости от настроек Flyway.

---

## 6. Заполненные шаблоны артефактов Flyway

### 6.1. `lab_09_flyway.toml` (конфигурация)

```toml
[environments.default]
url = "jdbc:postgresql://localhost:5432/eshop"
user = "postgres"
password = "123456"
locations = ["filesystem:./migrations"]

[flyway]
cleanDisabled = true
validateOnMigrate = true
outOfOrder = false
baselineOnMigrate = true
baselineVersion = "1"
```

### 6.2. `lab_09_V002__add_products_category.sql`

```sql
-- V002: добавить категории товаров

CREATE TABLE categories (
    id   SERIAL PRIMARY KEY,
    name TEXT NOT NULL UNIQUE
);

INSERT INTO categories (name) VALUES
    ('Электроника'),
    ('Периферия'),
    ('Аксессуары');

ALTER TABLE products ADD COLUMN category_id INTEGER REFERENCES categories(id);

UPDATE products SET category_id = CASE
    WHEN price >= 5000 THEN 1
    WHEN price >= 1000 THEN 2
    ELSE 3
END
WHERE category_id IS NULL;

COMMENT ON TABLE categories IS 'Категории товаров';
```

### 6.3. `lab_09_V003__create_promo_codes.sql`

```sql
-- V003: промокоды для заказов

CREATE TABLE promo_codes (
    id           SERIAL PRIMARY KEY,
    code         TEXT NOT NULL UNIQUE,
    discount_pct NUMERIC(5,2) NOT NULL CHECK (discount_pct BETWEEN 1 AND 99),
    valid_until  DATE,
    is_active    BOOLEAN NOT NULL DEFAULT TRUE
);

ALTER TABLE orders ADD COLUMN promo_code_id INTEGER REFERENCES promo_codes(id);

INSERT INTO promo_codes (code, discount_pct, valid_until) VALUES
    ('WELCOME10', 10.00, '2025-12-31'),
    ('SALE20',    20.00, '2024-10-01');
```

### 6.4. `lab_09_R__orders_summary_view.sql`

```sql
-- R__orders_summary_view: сводное представление заказов (пересоздаётся при изменении)

CREATE OR REPLACE VIEW orders_summary AS
SELECT c.name AS customer_name,
       c.region,
       o.status,
       COUNT(*)        AS order_count,
       SUM(o.total_amount) AS total_revenue
FROM   customers c
JOIN   orders o ON o.customer_id = c.id
GROUP  BY c.name, c.region, o.status;
```


### 6.5. `lab_09_migration_plan_V003.md` (заполненный план миграции V003)

# План миграции V003 — Создание таблиц promo_codes

## 1. Цель

Создать таблицу `promo_codes` для поддержки промокодов и связать её с таблицей `orders`.

## 2. Предусловия

- [x] Бэкап БД перед миграцией
- [x] Миграция V002 применена и проверена
- [x] MR с миграцией одобрен DBA

## 3. Изменения и риски

| Изменение | Риск | Уровень риска | Mitigation |
|-----------|------|---------------|------------|
| CREATE TABLE promo_codes | Нет блокировок | Низкий | — |
| ALTER TABLE orders ADD promo_code_id INT | Шорт-лок на ALTER | Средний | Применять в не-пиковое время |
| ALTER TABLE orders ADD CONSTRAINT fk_promo | Проверка FK | Средний | Индекс на promo_codes(id) |
| INSERT INTO promo_codes (данные) | Нет блокировок | Низкий | — |

## 4. SQL-верификация после деплоя

```sql
-- Проверка существования таблицы
SELECT EXISTS (SELECT 1 FROM information_schema.tables WHERE table_name = 'promo_codes');

-- Проверка FK
SELECT conname FROM pg_constraint WHERE conname LIKE '%promo%';

-- Проверка данных
SELECT count(*) FROM promo_codes;

-- Проверка связи orders -> promo_codes
SELECT count(*) FROM orders WHERE promo_code_id IS NOT NULL;
```

## 5. Стратегия отката при неудаче

1. Если миграция упала на шаге ALTER TABLE:
   - `ALTER TABLE orders DROP COLUMN promo_code_id;`
2. Если миграция упала на шаге FK:
   - `ALTER TABLE orders DROP CONSTRAINT fk_orders_promo_codes;`
3. После отката — исправить ошибку и запустить миграцию заново.

## 6. Checklist MR

- [x] SQL-файл валиден (`flyway validate`)
- [x] Есть обратный скрипт (rollback)
- [x] Индексы добавлены
- [x] Риск-анализ заполнен
- [x] План верификации готов
- [x] DBA одобрил MR
