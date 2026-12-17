# Лабораторная работа №8
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 0. Подготовка (решение проблемы с конфигом)
Сервер PostgreSQL был запущен с явным указанием библиотек через флаг `-c`, так как стандартный `brew services` не подхватывал изменения.

<img width="583" height="625" alt="Снимок экрана — 0" src="https://github.com/user-attachments/assets/bbced0ad-4bd1-4f16-addd-cb54dfc34866" />


## 1. pgAudit: аудит действий в БД

### 1.1. Установка и подключение
`pgAudit` был собран из исходников и добавлен в `shared_preload_libraries`. После перезапуска сервера расширение успешно создано.
<img width="648" height="481" alt="Снимок экрана — 1" src="https://github.com/user-attachments/assets/e105cb5c-5229-429d-80cb-883142505ca2" />
<img width="580" height="386" alt="Снимок экрана — 2" src="https://github.com/user-attachments/assets/8b3079da-63a6-48f7-848d-79ffe210de59" />
<img width="772" height="448" alt="Снимок экрана — 3" src="https://github.com/user-attachments/assets/e0f4eda5-1775-4274-b8f6-700685332be5" />


### 1.2. Настройка сессионного аудита
Настроены параметры `pgaudit.log = 'write,ddl,role'`. Проверено, что настройки применились.

<img width="664" height="353" alt="Снимок экрана — 4" src="https://github.com/user-attachments/assets/17bab819-5926-4e9f-8e84-a437fbaaecfa" />


### 1.3. Проверка аудита
Выполнены тестовые действия (INSERT, UPDATE, DELETE, CREATE TABLE, DROP TABLE). В лог-файле найдены строки с `AUDIT: SESSION`, подтверждающие запись.

<img width="658" height="351" alt="Снимок экрана — 5" src="https://github.com/user-attachments/assets/0b20703a-0bd9-45ad-9c11-69042af19047" />
<img width="649" height="605" alt="Снимок экрана — 6" src="https://github.com/user-attachments/assets/90ba2a58-5a13-41d6-8350-74914f8a3249" />


### 1.4. Объектный аудит через роль
Создана роль `eshop_auditor` и настроен аудит `read` для неё.

<img width="658" height="249" alt="Снимок экрана — 7" src="https://github.com/user-attachments/assets/323edeb0-8817-4da9-907a-7584440c2ce1" />


## 2. TLS: шифрование соединений

### 2.1. Проверка SSL
Изначально `ssl = off`.

<img width="652" height="257" alt="Снимок экрана — 8" src="https://github.com/user-attachments/assets/72b60106-aed6-4e78-9c74-05879fc73163" />


### 2.2. Включение SSL
Создан самоподписанный сертификат, включён `ssl = on`. После перезапуска проверено, что соединение использует TLS.

<img width="650" height="244" alt="Снимок экрана — 9" src="https://github.com/user-attachments/assets/d3bb74a8-420d-421b-a43c-56c3084e0529" />


### 2.3. Проверка через pg_stat_ssl
Текущее соединение использует `ssl = true`, протокол `TLSv1.3`, шифр `TLS_AES_256_GCM_SHA384`.

<img width="657" height="249" alt="Снимок экрана — 10" src="https://github.com/user-attachments/assets/9fa37027-7154-46be-a66d-9449e9ac342d" />


## 3. pgcrypto: шифрование данных

### 3.1. Установка расширения
`pgcrypto` установлен.

### 3.2. Шифрование телефонов
Добавлено поле `phone_encrypted`, данные зашифрованы.

<img width="655" height="374" alt="Снимок экрана — 11" src="https://github.com/user-attachments/assets/ac6890aa-44eb-42d0-aa99-e3f015ffc4c7" />


### 3.3. Расшифровка
Проверена расшифровка через `pgp_sym_decrypt` — данные возвращаются корректно.

<img width="660" height="198" alt="Снимок экрана — 12" src="https://github.com/user-attachments/assets/33c3074f-ccd9-4cda-94c6-289dbbd961fb" />


### 3.4. Права доступа
Под аналитиком `phone` маскирован (`***`), `phone_encrypted` — байты, недоступные без ключа.

<img width="1328" height="161" alt="Снимок экрана — 13" src="https://github.com/user-attachments/assets/8b843f89-3bcb-4d6d-8bd1-29f9f7742972" />


## 4. ИБ-чек-лист для eshop
Составлен и сохранён чек-лист `ib_checklist.md`.

<img width="649" height="558" alt="Снимок экрана — 14" src="https://github.com/user-attachments/assets/1db7032f-a20b-46ed-ba3a-4b211d439e3a" />


## 5. Самостоятельное задание

1. **Уровень защищённости ПДн для eshop (ФИО + email + телефон):** 3-й уровень защищённости (УЗ-3). Организационные меры: назначение ответственного за обработку ПДн, подписание согласий с пользователями, ограничение доступа сотрудников, обучение персонала, ведение журналов аудита, шифрование данных при передаче (TLS) и хранении (pgcrypto).

2. **Что делать, если ключ шифрования скомпрометирован:** Немедленно сменить ключ: расшифровать данные старым ключом, зашифровать новым, обновить ключ в Vault/HSM. Провести аудит доступа к данным, уведомить службу ИБ и, при необходимости, субъектов ПДн в соответствии с 152-ФЗ.

3. **Аудит SELECT для таблицы customers:**
Для аудита SELECT нужно настроить `pgaudit.log = 'read'` для роли `eshop_auditor` (или для конкретного пользователя).
Пример:
```sql
ALTER ROLE eshop_auditor SET pgaudit.log = 'read';
GRANT SELECT ON customers TO eshop_auditor;
После этого все SELECT-запросы от имени eshop_auditor будут записываться в лог с пометкой AUDIT: SESSION, ..., READ, SELECT, TABLE, public.customers.
```
---

## 6. Заполненный шаблон ИБ-чек-листа (`lab_08_ib_checklist.md`)

# Чек-лист информационной безопасности БД eshop

**Группа:** Пи 43  
**Студент:** Юлиана Никулина  
**Дата проверки:** 2026-12-09  
**Инстанс:** localhost:5432

## 1. Аутентификация и авторизация

| Критерий | Статус | Комментарий |
|----------|--------|-------------|
| pg_hba.conf настроен | да | scram-sha-256, для `app_backend` разрешён только `hostssl` |
| Роли созданы | да | `eshop_readonly`, `eshop_app`, `analyst_ivanova`, `app_backend`, `eshop_auditor` |
| Привилегии разграничены | да | аналитик может только SELECT; INSERT/UPDATE запрещены |
| RLS включён | да | на `customers`, политика по `app.current_region` |
| Пароли соответствуют политике | да | пароли заданы, пустых нет, хэши SCRAM-SHA-256 |

## 2. Сеть и транспорт

| Критерий | Статус | Комментарий |
|----------|--------|-------------|
| SSL/TLS включён | да | `ssl = on` |
| pg_stat_ssl показывает ssl=true | да | `ssl = t`, `TLSv1.3`, `TLS_AES_256_GCM_SHA384` |
| hostssl в pg_hba.conf | да | `hostssl eshop app_backend 127.0.0.1/32 scram-sha-256` |
| Порт 5432 не открыт наружу | да | доступ только локально (localhost), внешний доступ закрыт |

## 3. Аудит

| Критерий | Статус | Комментарий |
|----------|--------|-------------|
| pgAudit установлен | да | версия 16.2, в `shared_preload_libraries = 'pg_stat_statements,pgaudit'` |
| AUDIT-записи в логах | да | `AUDIT: SESSION,1,1,WRITE,INSERT,TABLE,public.customers,...` |
| Аудит DDL включён | да | `pgaudit.log = 'write,ddl,role'` — CREATE/DROP TABLE попали в лог |
| Аудит DML включён | да | INSERT/UPDATE/DELETE по `customers` попали в лог |

## 4. Шифрование данных

| Критерий | Статус | Комментарий |
|----------|--------|-------------|
| pgcrypto установлен | да | `CREATE EXTENSION pgcrypto` выполнено |
| Чувствительные данные зашифрованы | да | поле `phone_encrypted` (`BYTEA`) в `customers`, шифрование `pgp_sym_encrypt(phone, 'secret_key_2024')` |
| pgp_sym_decrypt работает | да | расшифровка возвращает исходные номера (`+7-900-0019937` и т.д.) |

## 5. Соответствие 152-ФЗ

| Критерий | Статус | Комментарий |
|----------|--------|-------------|
| Категории ПДн определены | да | общие ПДн (ФИО, email, phone) — 3-й уровень защищённости (УЗ-3) |
| Локализация БД на РФ | да | PostgreSQL развёрнут на локальном сервере в РФ |
| Шифрование ПДн | да | `phone_encrypted` через pgcrypto, TLS для передачи |
| Аудит доступа к ПДн | да | pgAudit (`write,ddl,role`), роль `eshop_auditor` |
| Документация по ИБ | да | заполнен `ib_checklist.md`, согласие на обработку ПДн, назначен ответственный |

## 6. Итоговый статус

| Раздел | Статус |
|--------|--------|
| Аутентификация и авторизация | ✓ |
| Сеть и транспорт | ✓ |
| Аудит | ✓ |
| Шифрование данных | ✓ |
| 152-ФЗ | ✓ |

**Дата проверки:** 2026-12-09  
**Проверил:** Никулина Ю.А.  
**Замечания:** нет
