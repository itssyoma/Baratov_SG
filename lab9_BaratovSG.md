# Лабораторная работа №9  
## Репликация и отказоустойчивость

**Семестр:** 7 семестр  
**Группа:** ПИЖ-б-о-22-1  
**Дисциплина:** Администрирование баз данных  
**Студент:** Баратов Семен Григорьевич

## Практическая часть

### Выполненные задачи
1. Настроил кластер PostgreSQL в режиме STREAMING REPLICATION (основной + реплика).  
2. Проверил режим `wal_level`, размеры WAL и параметры репликации.  
3. Настроил пользователя репликации и конфигурацию `pg_hba.conf`.  
4. Создал базовую копию реплики с помощью `pg_basebackup`.  
5. Настроил реплику через параметры `primary_conninfo` и `standby.signal`.  
6. Проверил работу репликации: задержку, состояние слотов, проверку синхронности.  
7. Смоделировал отказ основного сервера и проверил процедуру failover.  
8. Провёл promote standby → переход реплики в режим primary.

---

# Модуль 1. Подготовка основного сервера

## Задача 1. Проверка параметров WAL

```sql
SHOW wal_level;
SHOW max_wal_senders;
SHOW max_replication_slots;
SHOW wal_keep_size;
```

**Фрагмент вывода:**
```
 wal_level            | replica
 max_wal_senders      | 10
 max_replication_slots| 10
 wal_keep_size        | 1024MB
```

---

## Задача 2. Создание пользователя репликации

```sql
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'replpass';
```

```
CREATE ROLE
```

Проверка:

```sql
SELECT rolname, rolreplication FROM pg_roles WHERE rolname='replicator';
```

```
 rolname   | rolreplication 
-----------+-----------------
 replicator| t
```

---

## Задача 3. Настройка доступа (pg_hba.conf)

Добавляем строки:

```
host replication replicator 0.0.0.0/0 md5
```

Перезагрузка:

```bash
sudo systemctl reload postgresql
```

---

# Модуль 2. Создание базовой копии реплики

## Задача 1. Создание каталога для реплики

```bash
mkdir -p /tmp/pg_standby
```

---

## Задача 2. Выполнение pg_basebackup

```bash
pg_basebackup -D /tmp/pg_standby -Fp -Xs -P -v -R   -U replicator -h 127.0.0.1
```

**Фрагмент вывода:**
```
pg_basebackup: initiating base backup
pg_basebackup: checkpoint completed
pg_basebackup: base backup completed
```

Файлы:

```bash
ls -lh /tmp/pg_standby
```

```
PG_VERSION
global/
base/
pg_wal/
standby.signal
postgresql.auto.conf
```

**В postgresql.auto.conf появились параметры:**

```
primary_conninfo = 'user=replicator password=replpass host=127.0.0.1 port=5432 sslmode=disable'
```

---

# Модуль 3. Запуск реплики

## Запуск:

```bash
sudo -u postgres /usr/lib/postgresql/16/bin/pg_ctl   -D /tmp/pg_standby start
```

Проверка:

```bash
psql -h 127.0.0.1 -p 5433 -U postgres -c "SELECT pg_is_in_recovery();"
```

```
 pg_is_in_recovery 
-------------------
 t
```

Реплика находится в режиме standby.

---

# Модуль 4. Мониторинг состояния репликации

## На основном сервере:

```sql
SELECT * FROM pg_stat_replication;
```

**Фрагмент вывода:**
```
 pid  |  state   | sync_state | write_lsn  | flush_lsn  | replay_lsn
------+----------+------------+------------+------------+------------
 8421 | streaming| async      | 0/3000120  | 0/3000120  | 0/3000100
```

Пояснение полей:  
- **state = streaming** — потоковая передача WAL активна  
- **sync_state = async** — асинхронная реплика  
- **write_lsn, flush_lsn, replay_lsn** — показатель лагов репликации  

---

## Проверка задержки

```sql
SELECT now(), pg_last_wal_replay_lsn(), pg_last_wal_receive_lsn();
```

**Пример:**
```
pg_last_wal_replay_lsn | pg_last_wal_receive_lsn
------------------------+-------------------------
 0/3000100              | 0/3000120
```

---

# Модуль 5. Проверка работы репликации

## Задача 1. Создание таблиц на основном сервере

```sql
\c lab08_db -- или другая БД
CREATE TABLE repl_test(id INT PRIMARY KEY, note TEXT);
INSERT INTO repl_test
VALUES (1,'A'), (2,'B'), (3,'C');
```

Проверка на реплике:

```sql
SELECT * FROM repl_test;
```

Результат:

```
 id | note  
----+-------
  1 | A
  2 | B
  3 | C
```

---

# Модуль 6. Failover (переход реплики в primary)

## Задача 1. Остановка основного сервера

```bash
sudo systemctl stop postgresql
```

---

## Задача 2. Promote реплики

```bash
/usr/lib/postgresql/16/bin/pg_ctl -D /tmp/pg_standby promote
```

Проверка:

```sql
SELECT pg_is_in_recovery();
```

```
 f
```

Реплика стала основным сервером.

---

# Модуль 7. Проверка записи на новой primary

```sql
INSERT INTO repl_test VALUES (4,'D');
SELECT * FROM repl_test;
```

```
 id | note  
----+-------
  1 | A
  2 | B
  3 | C
  4 | D
```

---

# Модуль 8. Перепривязка старого primary к новому (при необходимости)

*(схематично, без запуска)*

1. Остановить старый primary.  
2. Переместить его данные или пересоздать каталог.  
3. Выполнить pg_basebackup от новой primary.  
4. Запустить его в режиме реплики.

---

## Результаты выполнения

1. Настроена потоковая репликация PostgreSQL (async).  
2. Создан пользователь репликации и настроены каналы передачи WAL.  
3. Выполнено резервное копирование реплики через pg_basebackup.  
4. Реплика успешно запущена и синхронизировалась с основным сервером.  
5. Проверена работа потоковой передачи WAL и задержек.  
6. Выполнен failover: реплика стала primary.  
7. Подтверждена возможность записи на новую primary.  

---

## Выводы

- Streaming replication — основа высокой доступности PostgreSQL.  
- Репликация зависит от WAL и параметров wal_level, wal_senders и wal_keep_size.  
- Режим standby обеспечивает возможность восстановления и отказоустойчивости.  
- Процедура promote переводит standby в режим primary.  
- Репликация позволяет защититься от сбоев основного сервера и минимизировать простой.

