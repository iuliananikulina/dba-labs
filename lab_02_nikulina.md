# Лабораторная работа №2
**Выполнила:** Юлиана Никулина
**Группа:** Пи 43

## 1. Схема базы данных eshop
База данных `eshop` успешно создана. В ней созданы 4 основные таблицы (`customers`, `products`, `orders`, `order_items`) и наполнены тестовыми данными. В процессе выполнения работы также были созданы таблицы `audit_log` и `price_history`.

### Просмотр в DBeaver
<img width="414" height="671" alt="Снимок экрана — 2026-12-01 в 11 17 37" src="https://github.com/user-attachments/assets/b21de115-188f-45c1-ae02-86085b9913c2" />


### ER-диаграмма
<img width="752" height="847" alt="Снимок экрана — 2026-12-01 в 11 19 30" src="https://github.com/user-attachments/assets/75ce57d9-871c-41fe-b4cf-c3228052006e" />


## 2. Ролевая модель и проверка прав
Созданы роли `eshop_readonly`, `eshop_app` и пользователи `analyst_ivanova`, `app_backend`. Проверено, что аналитик может читать данные, но не может их изменять.

<img width="572" height="466" alt="Снимок экрана — 2026-12-01 в 10 39 09" src="https://github.com/user-attachments/assets/4b0edd78-72eb-49cb-9e9c-f88b5195db3e" />


## 3. Row-Level Security (RLS)
Включена защита на уровне строк для таблицы `customers`. Аналитик видит только клиентов из своего региона (MSK или SPB).

<img width="576" height="621" alt="Снимок экрана — 2026-12-01 в 10 41 30" src="https://github.com/user-attachments/assets/6c226f61-caba-4c1d-b73d-bde2ac58c372" />


## 4. ALTER DEFAULT PRIVILEGES
Проверено, что `ALTER DEFAULT PRIVILEGES` автоматически выдает права на новые таблицы (для `analyst_ivanova`), а без него роль `analyst_petrov` не получает доступ к новой таблице `price_history`.

<img width="588" height="575" alt="Снимок экрана — 2026-12-01 в 11 11 33" src="https://github.com/user-attachments/assets/a473b9fb-5b9a-4b8f-bb61-6306a28fe29a" />


## 5. Самостоятельное задание
1. Создана роль `eshop_manager` с правами на все таблицы (`SELECT`, `INSERT`, `UPDATE`).
2. Добавлена политика RLS для `app_backend` (видит только заказы в статусе `pending` и `processing`).
3. Построена ролевая иерархия в Mermaid.
<img width="1440" height="821" alt="Снимок экрана — 2026-12-01 в 11 13 18" src="https://github.com/user-attachments/assets/3fe43e76-4a40-443f-931c-d8f188b7a121" />
