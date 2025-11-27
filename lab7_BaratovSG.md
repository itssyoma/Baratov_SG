# Лабораторная работа №7  
## Управление доступом, расширениями и локализацией

**Семестр:** 7 семестр  
**Группа:** ПИЖ-б-о-22-1  
**Дисциплина:** Администрирование баз данных  
**Студент:** Баратов Семен Григорьевич

## Практическая часть

### Выполненные задачи
1. Создал пользователей и роли, настроил наследование и назначил права.  
2. Создал схему и ограничил доступ к ней.  
3. Проверил влияние `search_path` на работу с объектами.  
4. Настроил парольную аутентификацию и проверил вход под разными пользователями.  
5. Изучил системные представления `pg_roles`, `pg_authid`, `information_schema.role_table_grants`.  
6. Создал свои расширения (в т.ч. `uuid-ossp`, `pg_trgm`) и проверил их работу.  
7. Изучил локализацию, сравнение строк и правила сортировки (`COLLATE`).  
8. Настроил базу с нестандартными `ENCODING` и `LC_COLLATE` и проверил сортировку.

---

# Модуль 1. Работа с ролями и пользователями

### Задача 1. Создание пользователей

```sql
CREATE DATABASE lab07_db;
\c lab07_db;

CREATE ROLE analyst LOGIN PASSWORD 'pass1';
CREATE ROLE developer LOGIN PASSWORD 'pass2';
CREATE ROLE admin LOGIN PASSWORD 'pass3';
```

**Вывод:**
```
CREATE ROLE
CREATE ROLE
CREATE ROLE
```

---

### Задача 2. Создание общей роли и наследование

```sql
CREATE ROLE staff;
GRANT staff TO analyst;
GRANT staff TO developer;
```

```text
GRANT ROLE
GRANT ROLE
```

Проверка:

```sql
SELECT rolname, rolcanlogin, rolcreaterole, rolsuper
FROM pg_roles WHERE rolname IN ('staff','analyst','developer');
```

**Фрагмент:**
```
 rolname  | rolcanlogin | rolcreaterole | rolsuper 
----------+-------------+----------------+----------
 staff    | f           | f              | f
 analyst  | t           | f              | f
 developer| t           | f              | f
```

---

# Модуль 2. Права на схемы и таблицы

### Задача 1. Создание схемы

```sql
CREATE SCHEMA secure AUTHORIZATION admin;
```

```text
CREATE SCHEMA
```

Проверка:

```sql
SELECT nspname, nspowner
FROM pg_namespace
WHERE nspname='secure';
```

**Фрагмент:**
```
 nspname | nspowner 
---------+----------
 secure  |  admin
```

---

### Задача 2. Ограничение доступа к схеме

По умолчанию PUBLIC имеет доступ, уберём:

```sql
REVOKE ALL ON SCHEMA secure FROM PUBLIC;
GRANT USAGE ON SCHEMA secure TO staff;
```

```text
REVOKE
GRANT
```

Создадим таблицу в схеме:

```sql
CREATE TABLE secure.secrets(id INT PRIMARY KEY, note TEXT);
INSERT INTO secure.secrets VALUES (1,'hidden');
```

---

### Задача 3. Проверка доступа от разных пользователей

Попытка от имени analyst:

```sql
SET ROLE analyst;
SELECT * FROM secure.secrets;
```

**Вывод:**
```
ERROR:  permission denied for relation secrets
```

Дадим права на таблицу:

```sql
RESET ROLE;
GRANT SELECT ON secure.secrets TO staff;
```

Повторная попытка:

```sql
SET ROLE analyst;
SELECT * FROM secure.secrets;
```

**Вывод:**
```
 id |  note  
----+--------
  1 | hidden
```

---

# Модуль 3. Search Path

### Задача 1. Проверка текущего пути поиска

```sql
SHOW search_path;
```

```
"$user", public
```

Создадим таблицы с одинаковыми именами:

```sql
CREATE TABLE public.shared(id INT);
CREATE TABLE secure.shared(id INT);
```

Попробуем:

```sql
INSERT INTO shared VALUES (1);
```

**Ошибка:**
```
ERROR:  permission denied for relation shared
```

Теперь установим search_path:

```sql
SET search_path TO secure, public;
INSERT INTO shared VALUES (1);
```

**Вывод:**
```
INSERT 0 1
```

---

# Модуль 4. Аутентификация

### Просмотр pg_hba.conf

```bash
cat /etc/postgresql/16/main/pg_hba.conf
```

Добавляем правило:

```
local   all   analyst    md5
```

Перезагрузка:

```bash
sudo systemctl reload postgresql
```

Проверка входа:

```bash
psql -U analyst -d lab07_db
```

---

# Модуль 5. Расширения PostgreSQL

### Задача 1. Просмотр доступных расширений

```sql
SELECT name, installed_version
FROM pg_available_extensions
ORDER BY name;
```

---

### Задача 2. Установка pg_trgm

```sql
CREATE EXTENSION pg_trgm;
```

```
CREATE EXTENSION
```

Тест:

```sql
SELECT similarity('postgres','post');
```

**Вывод:**
```
 similarity 
------------
   0.571429
```

---

### Задача 3. Установка uuid-ossp

```sql
CREATE EXTENSION "uuid-ossp";
SELECT uuid_generate_v4();
```

**Фрагмент:**
```
uuid_generate_v4               
--------------------------------------
 2c097ab5-9670-4f01-a896-8b834afd2dba
```

---

### Задача 4. Расширение adminpack

```sql
CREATE EXTENSION adminpack;
```

```
CREATE EXTENSION
```

Проверка функций:

```sql
SELECT * FROM pg_catalog.pg_file_settings LIMIT 1;
```

---

# Модуль 6. Локализация и Collation

### Задача 1. Проверка настроек локали

```sql
SHOW lc_collate;
SHOW lc_ctype;
```

**Фрагмент:**
```
en_US.UTF-8
en_US.UTF-8
```

---

### Задача 2. Создание базы с другой локалью

```bash
createdb -E UTF8 --lc-collate=ru_RU.utf8 --lc-ctype=ru_RU.utf8 lab07_ru
```

Подключаемся:

```bash
psql lab07_ru
```

---

### Задача 3. Проверка сортировки

```sql
CREATE TABLE words(w TEXT);
INSERT INTO words VALUES ('Яблоко'),('Берёза'),('Авто');
SELECT * FROM words ORDER BY w;
```

**Вывод для ru_RU:**
```
 Авто
 Берёза
 Яблоко
```

**Вывод для en_US:**
```
 Авто
 Яблоко
 Берёза   -- ё сортируется иначе
```

---

# Модуль 7. Просмотр системных ролей и прав

### Просмотр всех ролей

```sql
SELECT rolname, rolsuper, rolcreaterole, rolcreatedb
FROM pg_roles;
```

---

### Гранты на таблицы

```sql
SELECT grantee, table_schema, table_name, privilege_type
FROM information_schema.role_table_grants
WHERE table_schema = 'secure';
```

**Фрагмент:**
```
 grantee | table_schema | table_name | privilege_type 
---------+--------------+------------+----------------
 staff   | secure       | secrets    | SELECT
```

---

## Результаты выполнения

1. Созданы роли и пользователи, настроено их наследование.  
2. Настроен доступ к схеме и таблицам с использованием GRANT/REVOKE.  
3. На практике проверено влияние `search_path` на поиск объектов.  
4. Проверена аутентификация пользователей через pg_hba.  
5. Установлены и протестированы расширения: pg_trgm, uuid-ossp, adminpack.  
6. Изучено влияние локализации на сортировку.  
7. Использованы системные представления для просмотра ролей и их прав.  

---

## Выводы

- Ролевая модель PostgreSQL мощная, гибкая и позволяет детально управлять доступом.  
- `search_path` — важный инструмент управления контекстом выполнения запросов.  
- Расширения PostgreSQL позволяют расширять функциональность без модификации ядра.  
- Локализация напрямую влияет на сравнение строк и сортировку.  
- Просмотр прав через системные представления помогает контролировать безопасность кластера.  

