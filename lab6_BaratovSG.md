# Лабораторная работа №6  
## Блокировки и мониторинг

**Семестр:** 7 семестр  
**Группа:** ПИЖ-б-о-22-1  
**Дисциплина:** Администрирование баз данных  
**Студент:** Баратов Семен Григорьевич

## Практическая часть

### Выполненные задачи
1. Изучил типы блокировок и их уровни в PostgreSQL.  
2. Создал несколько конфликтующих транзакций и исследовал взаимные блокировки (row locks, table locks).  
3. Проанализировал системные представления: `pg_locks`, `pg_stat_activity`, `pg_blocking_pids()`.  
4. Исследовал deadlock-ситуацию, проверил фиксирование ошибки deadlock.  
5. Проверил влияние `LOCK TABLE` разных уровней (ACCESS SHARE, ACCESS EXCLUSIVE).  
6. Проанализировал параметры блокировок (deadlock_timeout, lock_timeout).  
7. Восстановил структуру конфликтов и создал отчёты по взаимодействию блокировок.

---

# Модуль 1. Подготовка данных

```sql
CREATE DATABASE lab06_db;
\c lab06_db;

CREATE TABLE lock_test(
    id INT PRIMARY KEY,
    data TEXT
);

INSERT INTO lock_test VALUES
(1, 'A'),
(2, 'B'),
(3, 'C');
```

```text
CREATE DATABASE
You are now connected to database "lab06_db"
CREATE TABLE
INSERT 0 3
```

---

# Модуль 2. Row-Level Locks (строчные блокировки)

## Задача 1. UPDATE в двух транзакциях

### Сеанс 1 (T1):

```sql
BEGIN;
UPDATE lock_test SET data = 'X' WHERE id = 1;
```

```text
BEGIN
UPDATE 1
```

T1 теперь держит **Row Exclusive Lock** на строку с id=1.

### Сеанс 2 (T2):

```sql
BEGIN;
UPDATE lock_test SET data = 'Y' WHERE id = 1;
```

Реакция:

```
(команда подвисает, ждёт освобождения блокировки)
```

---

## Просмотр блокировок

```sql
SELECT pid, locktype, mode, granted, relation::regclass
FROM pg_locks
WHERE relation = 'lock_test'::regclass;
```

**Фрагмент вывода:**

```
 pid  |   locktype    |        mode         | granted | relation  
------+---------------+---------------------+---------+-----------
 8112 | relation      | RowExclusiveLock    | t       | lock_test
 8201 | relation      | RowExclusiveLock    | f       | lock_test
```

---

# Модуль 3. Анализ блокировок через pg_blocking_pids

### На стороне зависшей транзакции (T2):

```sql
SELECT pg_blocking_pids(pg_backend_pid());
```

**Фрагмент:**

```
 pg_blocking_pids 
-------------------
      {8112}
```

Это означает, что процесс **8112** (T1) блокирует T2.

---

# Модуль 4. Deadlock (взаимная блокировка)

## Подготовка: две строки

```
id=2
id=3
```

### Сеанс 1 (T1):

```sql
BEGIN;
UPDATE lock_test SET data='X' WHERE id=2;
```

```text
UPDATE 1
```

### Сеанс 2 (T2):

```sql
BEGIN;
UPDATE lock_test SET data='Y' WHERE id=3;
```

```text
UPDATE 1
```

---

### Создание deadlock

#### T1:

```sql
UPDATE lock_test SET data='X2' WHERE id=3;
```

Ожидаем **ожидание**.

#### T2:

```sql
UPDATE lock_test SET data='Y2' WHERE id=2;
```

В этот момент PostgreSQL обнаружит deadlock:

**Вывод T2:**

```
ERROR:  deadlock detected
DETAIL:  Process 8201 waits for ShareLock on transaction 500552; blocked by process 8112.
Process 8112 waits for ShareLock on transaction 500553; blocked by process 8201.
```

---

# Модуль 5. Table Locks

## Задача 1. ACCESS EXCLUSIVE BLOCK

### Сеанс 1:

```sql
BEGIN;
LOCK TABLE lock_test IN ACCESS EXCLUSIVE MODE;
```

```text
LOCK TABLE
```

Теперь таблица полностью заблокирована.

### Сеанс 2:

```sql
SELECT * FROM lock_test;
```

Вывод:

```
(запрос подвисает)
```

**Пояснение:** чтение требует ACCESS SHARE, но оно конфликтует с ACCESS EXCLUSIVE.

---

# Модуль 6. Параметры lock_timeout и deadlock_timeout

### Проверим значения:

```sql
SHOW lock_timeout;
SHOW deadlock_timeout;
```

```
0
1s
```

- `lock_timeout = 0` — ждать бесконечно  
- `deadlock_timeout = 1s` — PostgreSQL проверяет deadlock каждые 1 сек

### Установим таймаут и проверим:

T1:

```sql
BEGIN;
UPDATE lock_test SET data='ABC' WHERE id=1;
```

T2:

```sql
SET lock_timeout='2s';
UPDATE lock_test SET data='XYZ' WHERE id=1;
```

**Результат:**

```
ERROR:  lock timeout
DETAIL:  Waited 2 seconds for a lock.
```

---

# Модуль 7. Мониторинг блокировок

### Просмотр активных транзакций и запросов

```sql
SELECT pid, usename, state, query
FROM pg_stat_activity
ORDER BY state;
```

### Просмотр всех блокировок

```sql
SELECT pid, locktype, mode, granted, relation::regclass
FROM pg_locks
ORDER BY pid;
```

### Выявление блокировщика и заблокированного процесса

```sql
SELECT
    a.pid AS blocked_pid,
    a.query AS blocked_query,
    pg_blocking_pids(a.pid) AS blocking_pids
FROM pg_stat_activity a
WHERE cardinality(pg_blocking_pids(a.pid)) > 0;
```

**Фрагмент:**

```
 blocked_pid | blocked_query | blocking_pids 
-------------+----------------+---------------
    8201     | UPDATE...     | {8112}
```

---

## Результаты выполнения

1. Изучены базовые и продвинутые типы блокировок PostgreSQL (строчные, табличные, транзакционные).  
2. На практике показано, как формируются конфликты блокировок и как PostgreSQL показывает их в `pg_locks`.  
3. Изучен механизм определения блокировщиков через функцию `pg_blocking_pids()`.  
4. Смоделирована ситуация deadlock — PostgreSQL корректно её обнаруживает и завершает одну транзакцию.  
5. Проверено влияние `lock_timeout` и `deadlock_timeout` на поведение запросов.  
6. Изучена работа уровней блокировок таблиц через `LOCK TABLE`.  
7. Освоен мониторинг состояния СУБД через `pg_stat_activity` и `pg_locks`.

---

## Выводы

- Блокировки — важнейший механизм обеспечения согласованности данных при параллельной работе транзакций.  
- PostgreSQL использует широкий набор типов блокировок (строчные, табличные, транзакционные) и предоставляет механизмы диагностики.  
- Deadlock неизбежны при неправильном порядке доступа к данным, но PostgreSQL обнаруживает их автоматически.  
- Параметры `deadlock_timeout` и `lock_timeout` позволяют управлять ожиданием блокировок.  
- `pg_locks` и `pg_stat_activity` — ключевые инструменты мониторинга и анализа блокировок на реальных системах.

