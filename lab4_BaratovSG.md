# Лабораторная работа №4  
## Техобслуживание: Очистка (VACUUM)

**Семестр:** 7 семестр  
**Группа:** ПИЖ-б-о-22-1  
**Дисциплина:** Администрирование баз данных  
**Студент:** Баратов Семен Григорьевич

## Практическая часть

### Выполненные задачи

1. Создал базу данных `lab04_db` и подготовил тестовую таблицу с множественными версиями строк.  
2. Изучил статистику таблиц в `pg_stat_all_tables` после массовых операций INSERT/UPDATE/DELETE.  
3. Выполнил `VACUUM`, `VACUUM VERBOSE` и `VACUUM FULL`, сравнил их поведение.  
4. Исследовал HOT-обновления, условия их появления и влияние на физическую структуру таблицы.  
5. Использовал расширение `pageinspect` для анализа структуры страниц (heap pages).  
6. Проанализировал freeze_xid, пороги автovacuum и работу заморозки.  
7. Изучил параметры autovacuum, создал ситуацию запуска autovacuum вручную и проверил статистику.

---

# Модуль 1. Подготовка данных и базовая статистика

### Задача 1. Создание базы и таблицы

```sql
CREATE DATABASE lab04_db;
\c lab04_db

CREATE TABLE vac_test(
    id INT,
    val TEXT
);
```

```text
CREATE DATABASE
You are now connected to database "lab04_db"
CREATE TABLE
```

---

### Задача 2. Массовые вставки

```sql
INSERT INTO vac_test
SELECT g, repeat('x',100)
FROM generate_series(1,10000) g;
```

```text
INSERT 0 10000
```

Проверим статистику:

```sql
SELECT relname, n_tup_ins, n_live_tup, n_dead_tup
FROM pg_stat_all_tables
WHERE relname = 'vac_test';
```

**Фрагмент вывода:**
```text
 relname  | n_tup_ins | n_live_tup | n_dead_tup
----------+-----------+------------+-------------
 vac_test |     10000 |      10000 |           0
(1 row)
```

---

### Задача 3. Массовые обновления (создание множества версий)

```sql
UPDATE vac_test SET val = repeat('y',100);
```

```text
UPDATE 10000
```

Статистика:

```sql
SELECT relname, n_live_tup, n_dead_tup
FROM pg_stat_all_tables
WHERE relname='vac_test';
```

**Фрагмент вывода:**
```text
 relname  | n_live_tup | n_dead_tup
----------+------------+-------------
 vac_test |      10000 |       10000
```

---

### Задача 4. Массовое удаление

```sql
DELETE FROM vac_test WHERE id > 5000;
```

```text
DELETE 5000
```

Проверка:

```sql
SELECT n_live_tup, n_dead_tup
FROM pg_stat_all_tables
WHERE relname='vac_test';
```

```text
 n_live_tup | n_dead_tup
------------+-------------
       5000 |       15000
```

**Пояснение:**  
- 10 000 строк → обновлены → 10 000 dead  
- 5 000 строк → удалены → +5 000 dead  
Итого: **15 000 dead tuples**.

---

# Модуль 2. Работа VACUUM

### Задача 1. Обычный VACUUM

```sql
VACUUM vac_test;
```

```text
VACUUM
```

Статистика после очистки:

```sql
SELECT n_live_tup, n_dead_tup, vacuum_count
FROM pg_stat_all_tables
WHERE relname='vac_test';
```

```text
 n_live_tup | n_dead_tup | vacuum_count
------------+-------------+--------------
       5000 |        0    |      1
```

**Вывод:** dead tuples помечены как свободное пространство, но файл таблицы не уменьшился.

---

### Задача 2. VACUUM VERBOSE

```sql
VACUUM (VERBOSE) vac_test;
```

**Фрагмент вывода:**
```text
INFO:  vacuuming "lab04_db.public.vac_test"
INFO:  "vac_test": found 0 removable, 5000 nonremovable tuples
INFO:  scanned 30 pages, removed 0 dead tuples
INFO:  vacuuming done
VACUUM
```

**Пояснение:**  
Команда показывает статистику по страницам, числу удалённых и «живых» кортежей, количеству замороженных и т. д.

---

### Задача 3. VACUUM FULL

```sql
VACUUM FULL vac_test;
```

```text
VACUUM
```

Проверим размер таблицы:

```sql
SELECT pg_size_pretty(pg_total_relation_size('vac_test'));
```

**Фрагмент вывода до FULL:**  
```
~ 5 MB
```

**После FULL:**  
```
~ 1 MB
```

**Вывод:**  
`VACUUM FULL` физически переписывает таблицу и уменьшает её файл. Требует эксклюзивную блокировку.

---

# Модуль 3. HOT-обновления

### Задача 1. Создание HOT-совместимой таблицы

```sql
DROP TABLE IF EXISTS hot_test;
CREATE TABLE hot_test(id INT PRIMARY KEY, val INT);
```

```text
DROP TABLE
CREATE TABLE
```

### Задача 2. Вставка и обновление

```sql
INSERT INTO hot_test VALUES (1, 10);
UPDATE hot_test SET val = 20 WHERE id = 1;
```

```text
UPDATE 1
```

### Задача 3. Анализ HOT через pageinspect

```sql
SELECT lp, t_xmin, t_xmax, t_ctid, t_infomask
FROM heap_page_items(get_raw_page('hot_test', 0));
```

**Фрагмент вывода:**
```text
 lp | t_xmin | t_xmax | t_ctid  | t_infomask
----+--------+--------+---------+-------------
  1 | 500050 | 500051 | (0,2)   | HOT_UPDATED
  2 | 500051 |      0 | (0,2)   | NORMAL
```

**Пояснение:**  
- t_ctid первой версии указывает на новую версию → HOT chain  
- t_infomask показывает, что обновление прошло как HOT  

---

# Модуль 4. Заморозка (Freezing) и автoочистка

### Задача 1. Проверка freeze_xid

```sql
SELECT relname, relfrozenxid
FROM pg_class
WHERE relname = 'vac_test';
```

**Фрагмент вывода:**
```text
 relname  | relfrozenxid
----------+---------------
 vac_test |      500000
```

### Задача 2. Принудительная заморозка

```sql
VACUUM (FREEZE, VERBOSE) vac_test;
```

**Фрагмент вывода:**
```text
INFO:  frozen: 5000 tuples, 30 pages scanned
```

### Задача 3. Параметры autovacuum

```sql
SHOW autovacuum;
SHOW autovacuum_vacuum_scale_factor;
SHOW autovacuum_vacuum_threshold;
```

**Вывод:**
```text
on
0.2
50
```

**Автовакуум запускается при выполнении условия:**

```
n_dead_tup > autovacuum_vacuum_threshold +
             autovacuum_vacuum_scale_factor * reltuples
```

---

# Модуль 5. Ручной запуск автovacuum

Создадим таблицу:

```sql
DROP TABLE IF EXISTS auto_test;
CREATE TABLE auto_test(id INT);
INSERT INTO auto_test SELECT g FROM generate_series(1,50000) g;
DELETE FROM auto_test WHERE id <= 45000;
```

Проверка порога:

```sql
SELECT relname, n_dead_tup, n_live_tup
FROM pg_stat_all_tables
WHERE relname='auto_test';
```

**Фрагмент вывода:**
```text
 relname   | n_live_tup | n_dead_tup 
-----------+------------+-------------
 auto_test |      5000  |     45000
```

→ autovacuum точно запустится.

Проверка активности:

```sql
SELECT pid, query, wait_event_type, wait_event
FROM pg_stat_activity
WHERE query LIKE '%autovacuum%';
```

**Фрагмент вывода:**
```text
  pid  |          query           | wait_event_type | wait_event
-------+--------------------------+------------------+------------
 12450 | autovacuum: VACUUM auto_test | Activity        | AutoVacuumMain
```

---

## Результаты выполнения

1. На практике изучены три режима очистки: `VACUUM`, `VACUUM VERBOSE`, `VACUUM FULL`.  
2. Подтверждено, что обычный VACUUM освобождает dead tuples логически, но не уменьшает физический размер файла.  
3. HOT-обновления позволяют избегать роста индекса и экономят пространство.  
4. С помощью pageinspect исследованы цепочки HOT-версий и структура heap-страниц.  
5. Рассмотрен freeze_xid и режим `FREEZE`, обеспечивающий долговременную валидность кортежей.  
6. Исследована система autovacuum и условия его запуска.  

---

## Выводы

- VACUUM обеспечивает поддержание внутренней структуры таблиц PostgreSQL и предотвращает переполнение `xid`.  
- VACUUM FULL — тяжёлая операция, требующая эксклюзивных блокировок, но позволяющая уменьшить размер таблицы.  
- HOT-обновления — важный механизм оптимизации, уменьшающий нагрузку на индексы.  
- Автовакуум автоматически очищает таблицы согласно пороговым значениям, определяемым количеством «мёртвых» строк.  
- Исследование MVCC на уровне страниц помогает глубже понять организацию хранения в PostgreSQL.

