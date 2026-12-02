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
