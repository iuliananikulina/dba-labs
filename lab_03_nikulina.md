# Лабораторная работа №3
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 1. Логический дамп: pg_dump
Созданы дампы в разных форматах: plain (читаемый SQL), custom (рекомендуемый), только схема, только данные, только таблица `orders` и directory-формат. Файлы сохранены в папку `~/backup/eshop/`.
<img width="570" height="301" alt="Снимок экрана — 2026-12-01 в 15 05 24" src="https://github.com/user-attachments/assets/c7024ca5-5297-4159-9070-ccc4d02b88f8" />

## 2. Дамп глобальных объектов: pg_dumpall
Создан файл `globals.sql`, содержащий роли (`analyst_ivanova`, `app_backend` и др.) и их пароли (в виде хэшей).

<img width="582" height="626" alt="Снимок экрана — 2026-12-01 в 14 24 34" src="https://github.com/user-attachments/assets/05c44258-27e4-42a4-918d-8c9ecd0a0bfa" />


## 3. Физическое резервное копирование: pg_basebackup
Создана физическая копия кластера базы данных в папке `basebackup/`. Внутри находятся папки `base`, `pg_wal` и файлы конфигурации.

<img width="586" height="626" alt="Снимок экрана — 2026-12-01 в 14 31 01" src="https://github.com/user-attachments/assets/c8391cc8-24c2-4b96-888f-e3742a58014b" />


## 4. WAL-архивирование
Настроено непрерывное архивирование WAL-файлов. Проверено, что `failed_count = 0` и файлы успешно копируются в папку `wal_archive/`.

<img width="582" height="613" alt="Снимок экрана — 2026-12-01 в 14 37 33" src="https://github.com/user-attachments/assets/c74eef04-296a-4c92-a6e2-5e68bb2046bd" />


## 5. Стратегия резервного копирования
Заполнен регламент резервного копирования для базы `eshop` (сохранен в файл `backup_policy.md`).

<img width="581" height="533" alt="Снимок экрана — 2026-12-01 в 14 38 30" src="https://github.com/user-attachments/assets/d00884e0-75d6-4c3c-a897-2a3e4df0e6b3" />


## 6. Самостоятельное задание
Создан и запущен Bash-скрипт `backup_eshop.sh` для ежедневного резервного копирования с автоматическим удалением старых дампов (старше 14 дней).

### Ответы на вопросы:
1. **Что делает `date +%Y%m%d_%H%M`?** — Генерирует текущую дату и время в формате `ГодМесяцДень_ЧасыМинуты` (например, `20261201_1439`). Это нужно, чтобы каждый новый дамп получал уникальное имя и старые файлы не перезаписывались.
2. **Что делает `-mtime +14` у команды `find`?** — Параметр ищет файлы, которые не изменялись более 14 дней (то есть старше двух недель). В связке с `-delete` это автоматически удаляет старые резервные копии, чтобы диск не переполнялся.
3. **Как изменить скрипт, чтобы хранить дампы 30 дней?** — Нужно изменить значение переменной `RETAIN_DAYS` с `14` на `30`.
4. **Как проверить, что дамп корректен?** — Есть два способа: 
   1. Выполнить команду `pg_restore --list имя_дампа.dump` (если файл не поврежден, она выведет список всех таблиц и объектов внутри).
   2. Создать пустую тестовую базу данных (например, `eshop_test`), восстановить в неё дамп командой `pg_restore -d eshop_test имя_дампа.dump` и проверить, что все таблицы и данные на месте.


---

## 7. Артефакты по шаблонам (templates)

### 7.1. Регламент резервного копирования (`backup_policy.md`)

| Уровень           | Команда                | Частота       | Хранить    | Папка / цель             |
| ----------------- | ---------------------- | ------------- | ---------- | ------------------------ |
| Физический        | pg_basebackup          | Еженедельно   | 4 недели   | `backup/basebackup/`     |
| Логический        | pg_dump -Fc            | Ежедневно     | 14 дней    | `backup/eshop/`          |
| WAL-архив         | archive_command        | Непрерывно    | 7 дней     | `backup/wal_archive/`    |
| Глобальные роли   | pg_dumpall --globals   | Еженедельно   | 4 недели   | `backup/globals/`        |

### 7.2. Plain-дамп (`eshop_plain.sql`)

Создан командой:

`pg_dump -h localhost -U postgres -Fp eshop -f ~/backup/eshop/eshop_plain.sql`

Фрагмент:

```sql
--
-- PostgreSQL database dump
--

-- Dumped from database version 16.16 (Homebrew)
-- Dumped by pg_dump version 16.16 (Homebrew)

SET statement_timeout = 0;
SET lock_timeout = 0;
SET idle_in_transaction_session_timeout = 0;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = on;
SELECT pg_catalog.set_config('search_path', '', false);
SET check_function_bodies = false;
SET xmloption = content;
SET client_min_messages = warning;
SET row_security = off;

SET default_tablespace = '';
SET default_table_access_method = heap;

CREATE TABLE public.audit_log (
    id bigint NOT NULL,
    action text,
    created_at timestamp with time zone DEFAULT now()
);

ALTER TABLE public.audit_log OWNER TO postgres;

CREATE SEQUENCE public.audit_log_id_seq
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;

ALTER SEQUENCE public.audit_log_id_seq OWNER TO postgres;
ALTER SEQUENCE public.audit_log_id_seq OWNED BY public.audit_log.id;

CREATE TABLE public.customers (
...
```

Полный дамп содержит `CREATE TABLE customers` и `COPY customers` (данные).

### 7.3. Дамп глобальных объектов (`globals.sql`)

Создан командой:

`pg_dumpall -h localhost -U postgres --globals-only -f ~/backup/eshop/globals.sql`

Фрагмент:

```sql
--
-- PostgreSQL database cluster dump
--

SET default_transaction_read_only = off;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = on;

--
-- Roles
--

CREATE ROLE analyst_ivanova;
ALTER ROLE analyst_ivanova WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN NOREPLICATION NOBYPASSRLS PASSWORD 'SCRAM-SHA-256$4096:V0IJb9CzL8jGw7N5oLxV8g==$8msCvpxVlgCb8Onr193dxFEVopvEEraqTdq+wvqt9bM=:px6dV8VEO4izPBQpeMANgy5sB93hVR5DMQAmJufYCNI=';

CREATE ROLE analyst_petrov;
ALTER ROLE analyst_petrov WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN NOREPLICATION NOBYPASSRLS PASSWORD 'SCRAM-SHA-256$4096:k7J9DC+zvqdot+3lZXCYUw==$ykCduHtZ2jOLUmxzsN432rFC6S6+UnfD+jOalj76yQQ=:eeF/6VZwgev5w2gz2A2zz2qwoL9YkTycVIzJepkWOz0=';

CREATE ROLE app_backend;
ALTER ROLE app_backend WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN NOREPLICATION NOBYPASSRLS PASSWORD 'SCRAM-SHA-256$4096:7noDmM8HfNBkW7S/eLrIOA==$0lHKGsoKTBk6zC+LgzYyeIALoc4fV1JrL6eSwUWQTOw=:UYlO4uHw3x0oI+qMnJFU4LYO0imcLHcXXwtLFVwKusU=';

CREATE ROLE eshop_app;
ALTER ROLE eshop_app WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;

CREATE ROLE eshop_readonly;
ALTER ROLE eshop_readonly WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;

CREATE ROLE eshop_report;
ALTER ROLE eshop_report WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;

--
-- Role memberships
--

GRANT eshop_app TO app_backend WITH INHERIT TRUE GRANTED BY elizavetanikulina;
GRANT eshop_readonly TO analyst_ivanova WITH INHERIT TRUE GRANTED BY elizavetanikulina;
GRANT eshop_report TO analyst_petrov WITH INHERIT TRUE GRANTED BY elizavetanikulina;
```
