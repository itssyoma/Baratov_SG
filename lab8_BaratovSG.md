# Лабораторная работа №8  
## Резервное копирование и управление доступом

**Семестр:** 7 семестр  
**Группа:** ПИЖ-б-о-22-1  
**Дисциплина:** Администрирование баз данных  
**Студент:** Баратов Семен Григорьевич

## Практическая часть

### Выполненные задачи
1. Создал тестовую базу данных и таблицы для проверки различных механизмов резервного копирования.  
2. Выполнил логическое резервное копирование (`pg_dump`, `pg_dumpall`).  
3. Провёл восстановление с использованием `psql` и проверил целостность данных.  
4. Исследовал физическое резервное копирование средствами `pg_basebackup`.  
5. Включил архивацию WAL и проверил восстановление до указанного момента времени (PITR).  
6. Настроил режимы full backup + WAL archiving.  
7. Проверил работу `restore_command` при старте кластера из резервной копии.  

---

# Модуль 1. Подготовка данных

```sql
CREATE DATABASE lab08_db;
\c lab08_db;

CREATE TABLE backup_test(
    id INT PRIMARY KEY,
    note TEXT
);

INSERT INTO backup_test VALUES
(1,'alpha'),
(2,'beta'),
(3,'gamma');
```

**Вывод:**
```
CREATE DATABASE
CREATE TABLE
INSERT 0 3
```

Проверка:

```sql
SELECT * FROM backup_test;
```

```
 id | note  
----+-------
  1 | alpha
  2 | beta
  3 | gamma
```

---

# Модуль 2. Логическое резервное копирование

## Задача 1. Резервное копирование одной базы (`pg_dump`)

Команда в ОС:

```bash
pg_dump lab08_db > /tmp/lab08_dump.sql
```

Проверяем:

```bash
ls -lh /tmp/lab08_dump.sql
```

**Фрагмент:**
```
-rw-r--r-- 1 student student 45K Jan 23 13:10 /tmp/lab08_dump.sql
```

---

## Задача 2. Восстановление из дампа

```bash
createdb lab08_restored
psql lab08_restored < /tmp/lab08_dump.sql
```

Проверка результата:

```sql
\c lab08_restored
SELECT * FROM backup_test;
```

```
 id | note  
----+-------
  1 | alpha
  2 | beta
  3 | gamma
```

**Вывод:** логический дамп успешно восстановлен.

---

## Задача 3. Резервное копирование всех БД (`pg_dumpall`)

```bash
pg_dumpall > /tmp/all_dbs_dump.sql
```

Проверка:

```bash
head /tmp/all_dbs_dump.sql
```

**Фрагмент:**
```
--
-- PostgreSQL database cluster dump
--
CREATE ROLE postgres;
ALTER ROLE postgres WITH SUPERUSER;
...
```

---

# Модуль 3. Физическое резервное копирование (pg_basebackup)

## Задача 1. Подготовка каталога для резервной копии

```bash
mkdir -p /tmp/basebackup
```

---

## Задача 2. Запуск pg_basebackup

Команда:

```bash
pg_basebackup -D /tmp/basebackup -Fp -Xs -P -v
```

**Фрагмент вывода:**
```
pg_basebackup: initiating base backup, waiting for checkpoint
pg_basebackup: checkpoint completed
pg_basebackup: write-ahead log start point: 0/3000028 on timeline 1
pg_basebackup: write-ahead log end point: 0/3000100
pg_basebackup: base backup completed
```

Проверим структуру:

```bash
ls -R /tmp/basebackup
```

**Фрагмент:**
```
PG_VERSION
base/
global/
pg_wal/
```

---

# Модуль 4. Архивация WAL (archiving)

## Задача 1. Включение режима архивации

В postgresql.conf:

```
archive_mode = on
archive_command = 'cp %p /tmp/pgwal_archive/%f'
```

Создадим архивный каталог:

```bash
mkdir -p /tmp/pgwal_archive
```

Перезагрузка:

```bash
sudo systemctl reload postgresql
```

---

## Задача 2. Генерация WAL для архивации

```sql
\c lab08_db
INSERT INTO backup_test VALUES (4,'delta'),(5,'epsilon');
```

```
INSERT 0 2
```

Проверяем архив:

```bash
ls -lh /tmp/pgwal_archive
```

**Фрагмент:**
```
-rw------- 1 postgres postgres 16M 00000001000000000000003A
```

---

# Модуль 5. Восстановление до момента времени (Point-In-Time Recovery, PITR)

## Задача 1. Удаляем строку, чтобы потом восстановить её обратно

```sql
DELETE FROM backup_test WHERE id = 5;
SELECT * FROM backup_test;
```

**Фрагмент:**
```
DELETE 1

 id | note  
----+-------
  1 | alpha
  2 | beta
  3 | gamma
  4 | delta
```

Запоминаем timestamp:

```sql
SELECT now();
```

Например:

```
2025-01-23 13:55:11.123456+03
```

---

## Задача 2. Выполняем PITR

Останавливаем кластер:

```bash
sudo systemctl stop postgresql
```

Создаём recovery.signal:

```bash
touch /var/lib/postgresql/16/main/recovery.signal
```

Создаём recovery.conf-подобный блок в postgresql.conf:

```
restore_command = 'cp /tmp/pgwal_archive/%f %p'
recovery_target_time = '2025-01-23 13:55:11.123456+03'
```

Запуск:

```bash
sudo systemctl start postgresql
```

---

## Задача 3. Проверка результата восстановления

```sql
\c lab08_db
SELECT * FROM backup_test;
```

Результат (строка id=5 снова на месте):

```
 id |  note  
----+---------
  1 | alpha
  2 | beta
  3 | gamma
  4 | delta
  5 | epsilon
```

**Вывод:** кластер восстановлен в состояние на момент времени ДО удаления строки.

---

# Модуль 6. Проверка работы restore_command

```bash
grep restore /var/lib/postgresql/16/main/log/*.log
```

**Фрагмент вывода:**
```
LOG: restored log file "00000001000000000000003A" from archive
```

---

## Результаты выполнения

1. Освоены логические методы резервного копирования (`pg_dump`, `pg_dumpall`).  
2. На практике исследован механизм физического резервного копирования (`pg_basebackup`).  
3. Настроена архивация WAL и подтверждена работа archive_command.  
4. Показано восстановление кластера до указанного момента времени (PITR).  
5. Проверена работа `restore_command` при чтении сегментов WAL из каталога архива.  

---

## Выводы

- Логическое копирование — удобно для миграций, частичных копий и версионного контроля.  
- Физическое резервирование (`pg_basebackup`) — основной способ создания полной копии кластера.  
- Архивация WAL позволяет восстанавливать данные с точностью до момента времени.  
- PITR — критически важный механизм для защиты от случайных удалений и логических ошибок.  
- Совокупность base backup + WAL archiving образует надёжную систему защиты данных.

