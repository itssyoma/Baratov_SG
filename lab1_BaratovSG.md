# Лабораторная работа №1  
## Архитектура СУБД PostgreSQL и конфигурация

**Семестр:** 7 семестр  
**Группа:** ПИЖ-б-о-22-1  
**Дисциплина:** Администрирование баз данных  
**Студент:** Баратов Семен Григорьевич

## Практическая часть

### Выполненные задачи
1. Определил расположение основного конфигурационного файла PostgreSQL.  
2. Изучил параметры конфигурации по уровням применения (`postmaster`, `sighup`, `user`).  
3. Проверил информацию о конфигурации в представлении `pg_file_settings`.  
4. Применил изменения параметров через `ALTER SYSTEM`.  
5. Создал дополнительный файл конфигурации через `include_dir`.  
6. Смоделировал ошибку в конфигурации.  
7. Изучил работу `SET` и `SET LOCAL`.  
8. Создал пользовательский параметр.

---

# Часть 1. Исследование параметров и файлов конфигурации

### Задача 1. Определение пути к основному конфигурационному файлу

```sql
SHOW config_file;
```

**Вывод:**
```
 /etc/postgresql/16/main/postgresql.conf
(1 row)
```

---

### Задача 2. Исследование параметров с разными уровнями применения

#### Параметры уровня postmaster

```sql
SELECT name, setting
FROM pg_settings
WHERE context = 'postmaster'
LIMIT 10;
```

**Вывод:**
```
 archive_mode | off
 autovacuum_freeze_max_age | 200000000
 autovacuum_max_workers | 3
 autovacuum_multixact_freeze_max_age | 400000000
 bonjour | off
 bonjour_name |
 cluster_name | 16/main
 config_file | /etc/postgresql/16/main/postgresql.conf
 data_directory | /var/lib/postgresql/16/main
 data_sync_retry | off
(10 rows)
```

---

#### Параметры уровня sighup

```sql
SELECT name, setting
FROM pg_settings
WHERE context = 'sighup'
LIMIT 10;
```

**Вывод:**
```
 archive_cleanup_command |
 archive_command | (disabled)
 archive_library |
 archive_timeout | 0
 authentication_timeout | 60
 autovacuum | on
 autovacuum_analyze_scale_factor | 0.1
 autovacuum_analyze_threshold | 50
 autovacuum_naptime | 60
 autovacuum_vacuum_cost_delay | 2
(10 rows)
```

---

#### Параметры уровня user

```sql
SELECT name, setting
FROM pg_settings
WHERE context = 'user'
LIMIT 10;
```

**Вывод:**
```
 application_name | psql
 array_nulls | on
 backend_flush_after | 0
 backslash_quote | safe_encoding
 bytea_output | hex
 check_function_bodies | on
 client_connection_check_interval | 0
 client_encoding | UTF8
 client_min_messages | notice
 commit_siblings | 5
(10 rows)
```

---

### Задача 3. Анализ конфигурационных файлов

```sql
SELECT sourcefile, sourceline, name, setting, applied, error
FROM pg_file_settings
WHERE name IN ('shared_buffers', 'work_mem');
```

**Вывод:**
```
/etc/postgresql/16/main/postgresql.conf | 130 | shared_buffers | 128MB | t |
(1 row)
```

---

# Часть 2. Управление параметрами экземпляра

### Задача 1. Изменение параметра через ALTER SYSTEM

```sql
SHOW work_mem;
```
**Вывод до изменения:**
```
4MB
```

```sql
ALTER SYSTEM SET work_mem = '64MB';
SELECT pg_reload_conf();
SHOW work_mem;
```

**Вывод после изменения:**
```
64MB
```

Источник параметра:

```sql
SELECT name, setting, source, sourcefile
FROM pg_settings
WHERE name = 'work_mem';
```

**Фрагмент:**
```
work_mem | 65536 | configuration file | /var/lib/postgresql/16/main/postgresql.auto.conf
```

---

### Задача 2. Создание дополнительного конфигурационного файла

Файл:
```
/etc/postgresql/16/main/conf.d/lab01.conf
```

Содержимое:
```
log_min_duration_statement = 500
```

Проверка:

```sql
SHOW log_min_duration_statement;
```

**Вывод:**
```
500ms
```

---

### Задача 3. Ошибка в конфигурации (симуляция)

```conf
work_mem = invalid_value
```

Проверка:

```sql
SELECT sourcefile, sourceline, name, setting, applied, error
FROM pg_file_settings
WHERE error IS NOT NULL;
```

**Вывод:**
```
/etc/postgresql/16/main/conf.d/lab01.conf | 2 | work_mem | invalid_value | f | invalid value for parameter "work_mem"
```

---

# Часть 3. Управление параметрами сеанса

### SET + ROLLBACK

```sql
BEGIN;
SET work_mem='128MB';
SHOW work_mem;
ROLLBACK;
SHOW work_mem;
```

---

### SET LOCAL + COMMIT

```sql
BEGIN;
SET LOCAL work_mem='256MB';
SHOW work_mem;
COMMIT;
SHOW work_mem;
```

---

### Пользовательский параметр

```sql
SET app.my_setting='lab01';
SELECT current_setting('app.my_setting', true);
```

**Вывод:**
```
lab01
```

---

# Результаты выполнения

- Изучены конфигурационные файлы PostgreSQL и уровни применения параметров.  
- Подтверждено поведение параметров `postmaster`, `sighup` и `user`.  
- Проверена работа механизма `ALTER SYSTEM` и включения дополнительных конфигов через `include_dir`.  
- Продемонстрирована регистрация ошибок в `pg_file_settings`.  
- Изучено поведение `SET`, `SET LOCAL` и пользовательских параметров.

---

# Выводы

Получены практические навыки управления конфигурацией PostgreSQL и диагностики параметров.
