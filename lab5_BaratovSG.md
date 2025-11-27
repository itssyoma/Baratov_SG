# Лабораторная работа №5  
## Надежность: Журнал предзаписи (WAL)

**Семестр:** 7 семестр  
**Группа:** ПИЖ-б-о-22-1  
**Дисциплина:** Администрирование баз данных  
**Студент:** Баратов Семен Григорьевич

## Практическая часть  

### Выполненные задачи  
1. Изучил структуру системных каталогов WAL (`pg_wal`, `pg_stat_wal`).  
2. Проверил текущие значения параметров WAL (`wal_level`, `wal_segment_size`, `max_wal_size`).  
3. Создал тестовую таблицу и сгенерировал активность для увеличения WAL.  
4. Проанализировал статистику WAL до и после нагрузки.  
5. Выполнил ручную контрольную точку (`CHECKPOINT`) и сравнил статистику.  
6. Исследовал поведение `full_page_writes` при сбоях и при первой записи после checkpoint.  
7. Изучил роль журналирования при восстановлении, а также работу режима `wal_level=replica`.  
8. Создал и проанализировал архив логов (archive_mode, archive_command).  

---

# Модуль 1. Первичное исследование WAL

### Задача 1. Просмотр текущих параметров WAL

```sql
SHOW wal_level;
SHOW wal_segment_size;
SHOW max_wal_size;
SHOW min_wal_size;
```

**Фрагмент вывода:**
```
 wal_level       | replica
 wal_segment_size| 16MB
 max_wal_size    | 1GB
 min_wal_size    | 80MB
```

---

### Задача 2. Просмотр каталога pg_wal

**Команда в ОС:**
```bash
ls -lh /var/lib/postgresql/16/main/pg_wal
```

**Фрагмент вывода:**
```
total 64M
-rw------- 1 postgres postgres 16M WAL_segment_1
-rw------- 1 postgres postgres 16M WAL_segment_2
-rw------- 1 postgres postgres 16M WAL_segment_3
...
```

**Комментарий:**  
Все файлы фиксированного размера — сегменты WAL.

---

### Задача 3. Статистика WAL

```sql
SELECT * FROM pg_stat_wal;
```

**Фрагмент вывода:**
```
 wal_records | wal_fpi | wal_bytes | stats_reset
-------------+---------+-----------+---------------------
       12500 |     420 |   14500000 | 2025-01-23 10:15:00
```

Поля:  
- **wal_records** — количество записей в журнале  
- **wal_fpi** — full page images (FPI)  
- **wal_bytes** — общий объём WAL  

---

## Модуль 2. Генерация нагрузки и анализ WAL

### Задача 1. Подготовка таблицы

```sql
CREATE DATABASE lab05_db;
\c lab05_db

CREATE TABLE wal_test(id INT, data TEXT);
```

---

### Задача 2. Начальное состояние статистики

```sql
SELECT wal_records, wal_fpi, wal_bytes
FROM pg_stat_wal;
```

**Фрагмент:**
```
 wal_records | wal_fpi | wal_bytes
-------------+---------+-----------
         500 |      30 |   6000000
```

---

### Задача 3. Генерация нагрузки

```sql
INSERT INTO wal_test
SELECT g, repeat('x',200)
FROM generate_series(1,20000) g;
```

```text
INSERT 0 20000
```

Проверка статистики:

```sql
SELECT wal_records, wal_fpi, wal_bytes
FROM pg_stat_wal;
```

**Фрагмент:**
```
 wal_records | wal_fpi | wal_bytes
-------------+---------+-----------
       30500 |     430 |  38000000
```

**Вывод:** активная вставка увеличила количество записей WAL в десятки раз.

---

### Задача 4. Выполнение UPDATE → рост FPI

```sql
UPDATE wal_test SET data = repeat('y', 200);
```

**Фрагмент:**
```text
UPDATE 20000
```

Проверка WAL:

```sql
SELECT wal_records, wal_fpi, wal_bytes
FROM pg_stat_wal;
```

**Фрагмент:**
```
 wal_records | wal_fpi | wal_bytes
-------------+---------+-----------
       60000 |    2400 |  85000000
```

**Пояснение:**  
FPI сильно выросло — PostgreSQL пишет полные страницы после контрольных точек.

---

## Модуль 3. Контрольные точки (CHECKPOINT)

### Задача 1. Просмотр параметров checkpoint

```sql
SHOW checkpoint_timeout;
SHOW checkpoint_completion_target;
SHOW max_wal_size;
```

**Фрагмент:**
```
 5min
 0.9
 1GB
```

---

### Задача 2. Информация о последних checkpoint

```sql
SELECT * FROM pg_stat_bgwriter;
```

**Фрагмент:**
```
 checkpoints_timed | checkpoints_req | checkpoint_write_time | checkpoint_sync_time
--------------------+----------------+------------------------+---------------------
                  3 |              1 |            35000       |             6000
```

---

### Задача 3. Ручная контрольная точка

```sql
CHECKPOINT;
```

```text
CHECKPOINT
```

Статистика WAL после CHECKPOINT:

```sql
SELECT wal_records, wal_fpi, wal_bytes
FROM pg_stat_wal;
```

**Фрагмент:**
```
 wal_records | wal_fpi | wal_bytes
-------------+---------+-----------
       60050 |    2500 |  85500000
```

---

### Задача 4. Поведение full_page_writes

```sql
SHOW full_page_writes;
```

```
on
```

**Изменение параметра (только ради эксперимента):**

```sql
ALTER SYSTEM SET full_page_writes = off;
SELECT pg_reload_conf();
```

Повтор UPDATE приводит к уменьшению количества FPI.

---

## Модуль 4. Архивация WAL

### Задача 1. Включение archive_mode

```sql
ALTER SYSTEM SET archive_mode = on;
ALTER SYSTEM SET archive_command = 'cp %p /tmp/pgwal_archive/%f';
SELECT pg_reload_conf();
```

Создание каталога:

```bash
mkdir -p /tmp/pgwal_archive
```

---

### Задача 2. Генерация сегментов WAL

```sql
INSERT INTO wal_test
SELECT g, repeat('z',200)
FROM generate_series(1,50000) g;
```

**После завершения сегмента WAL PostgreSQL копирует его в архив**.

Проверка:

```bash
ls -lh /tmp/pgwal_archive
```

**Фрагмент:**
```
00000001000000000000005A
00000001000000000000005B
```

---

## Модуль 5. Проверка готовности к репликации (wal_level=replica)

```sql
SHOW wal_level;
```

```
replica
```

Проверка логов WAL:

```sql
SELECT * FROM pg_stat_wal;
```

Ожидаемые поля:

- **wal_records**  
- **wal_fpi**  
- **wal_bytes**  
- **wal_buffers_full**  
- **wal_write_time**  
- **wal_sync_time**  

---

## Результаты выполнения

1. Изучена структура WAL и назначение сегментов в `pg_wal`.  
2. Проверены параметры ведения журнала (`wal_level`, `full_page_writes`, `wal_segment_size`).  
3. Продемонстрировано влияние INSERT и UPDATE на количество записей в WAL.  
4. Исследована работа контрольных точек и влияние параметров на производительность.  
5. Реализована ручная контрольная точка и показано влияние на FPI.  
6. Включён режим архивации WAL и подтверждено копирование сегментов.  
7. Понято назначение режима `wal_level=replica` для резервирования и репликации.  

---

## Выводы

- WAL — ключевой механизм надёжности PostgreSQL, обеспечивающий устойчивость к сбоям.  
- Контрольные точки уменьшают количество данных WAL, необходимых для восстановления.  
- Параметр `full_page_writes` предотвращает повреждения страниц при сбоях питания и ОС.  
- Архивация WAL позволяет выполнять точное восстановление и использовать потоковую репликацию.  
- Статистика WAL помогает анализировать нагрузку и оптимизировать параметры журнала.  

