## MYSQL ADMINISTRATION (UBUNTU, PERCONA SERVER 8.4)

Follows on from `mysql-basics-ubuntu.md`.

Prompts used in this guide:
- `$` is the Linux terminal. Do not type the `$`.
- `mysql>` is inside MySQL. Do not type the `mysql>`.

Contents:
1. SHOW commands
2. System databases
3. Connections and users
4. mysql_config_editor (log in without typing a password)
5. mysqladmin and `--execute`
6. mysqlimport, with the staff.txt assignment
7. Practice with real data: NASA CMAPSS

---

### 1. SHOW COMMANDS
`SHOW` displays information about the server and its databases.

**A command only runs when it ends with `;`.** If you press Enter without it, the prompt becomes `->` and MySQL waits for more. Type `;` and press Enter to run it, or press Ctrl+C to cancel.

These work anywhere:

| Command | What it shows |
|---|---|
| `SHOW DATABASES;` | All databases you can access |
| `SHOW ENGINES;` | Storage engines. InnoDB is the default |
| `SHOW PROCESSLIST;` | Who is connected and what they are running |
| `SHOW BINARY LOGS;` | Binary log files, which record data changes |
| `SHOW BINLOG EVENTS LIMIT 10;` | Entries inside the first binary log |
| `SHOW ERRORS;` | Errors from the last statement |
| `SHOW WARNINGS;` | Errors, warnings and notes from the last statement |

These need a database selected first with `USE`, or you get `No database selected`:

| Command | What it shows |
|---|---|
| `SHOW TABLES;` | Tables and views in the current database |
| `SHOW TABLES LIKE '%view%';` | Only names containing "view" |
| `SHOW TRIGGERS;` | Actions that run automatically when a table changes |
| `SHOW EVENTS;` | Scheduled jobs |

`SHOW CREATE` displays the statement that would recreate something. It needs a name:
```sql
mysql> SHOW CREATE DATABASE sys;
mysql> SHOW CREATE TABLE mysql.server_cost\G
mysql> SHOW CREATE USER 'root'@'localhost'\G
```

Change database, then list its tables:
```sql
mysql> USE sys;
mysql> SHOW TABLES;
mysql> SELECT DATABASE();
```
`SELECT DATABASE();` shows which database you are in.

---

### 2. SYSTEM DATABASES
MySQL comes with these databases. It needs them to run, so **do not delete them or edit their tables directly**.

| Database | What it holds | Use it to |
|---|---|---|
| `information_schema` | Facts about databases, tables, columns and privileges | Find out what exists |
| `mysql` | User accounts, privileges and server settings | Check users |
| `performance_schema` | Live measurements of what the server is doing | Investigate activity in detail |
| `sys` | Easy-to-read summaries of `performance_schema` | Find slow queries and busy users |
| `test` | Practice area in older versions | Not created by current versions. `mysql_secure_installation` removes it if present |

#### information_schema
```sql
mysql> USE information_schema;
mysql> SHOW TABLES;
mysql> DESCRIBE engines;
mysql> SELECT engine, support FROM engines;
mysql> DESCRIBE processlist;
mysql> SELECT id, user, db, time FROM processlist;
```
`DESCRIBE` (or `DESC`) lists a table's columns, so you know what you can select.

The number of tables depends on the version. MySQL 8.4 has about 78, and Percona Server adds some of its own. If your course says 60, it used another version.

#### mysql
```sql
mysql> USE mysql;
mysql> SHOW TABLES;
mysql> DESC user;
mysql> SELECT user, host FROM user;
mysql> SELECT * FROM server_cost;
```
The table is `user`, not `users`. Accounts such as `mysql.sys` and `mysql.session` are built in, so leave them alone.

#### performance_schema
```sql
mysql> USE performance_schema;
mysql> SHOW TABLES;
mysql> SELECT * FROM file_instances LIMIT 10;
```

#### sys
```sql
mysql> USE sys;
mysql> SHOW TABLES;
mysql> SELECT * FROM host_summary\G
```

#### A table belongs to one database
After `USE`, a plain table name is looked up only in that database. To reach another one, write `database.table`:
```sql
mysql> SELECT * FROM performance_schema.file_instances LIMIT 10;
mysql> SELECT user, host FROM mysql.user;
```
With the wrong database, you get an error:
```
mysql> SELECT * FROM mysql.file_instances;
ERROR 1146 (42S02): Table 'mysql.file_instances' doesn't exist
```
`file_instances` is in `performance_schema`, `server_cost` is in `mysql`, and `host_summary` is in `sys`.

**The pattern for exploring any database:**
1. `USE database_name;`
2. `SHOW TABLES;`
3. `DESC table_name;`
4. `SELECT * FROM table_name LIMIT 10;`

---

### 3. CONNECTIONS AND USERS
A MySQL account has two parts: `'user'@'host'`. The host is **where the user connects from**.

| Type | Example | Can connect from |
|---|---|---|
| Local | `'root'@'localhost'` | The MySQL server itself only |
| Specific host | `'app_user'@'webserver01'` | That named machine |
| Specific IP | `'app_user'@'192.168.10.10'` | That IP address |
| Network range | `'app_user'@'192.168.10.%'` | Any address starting with 192.168.10 |
| Any host | `'dba'@'%'` | Anywhere |

`'bob'@'localhost'` and `'bob'@'%'` are two separate accounts, each with its own password and privileges.

See the accounts, and which one you are using:
```sql
mysql> USE mysql;
mysql> DESC user;
mysql> SELECT user, host FROM user;
mysql> SELECT CURRENT_USER();
```

Create an account:
```sql
mysql> CREATE USER 'app_user'@'192.168.10.10' IDENTIFIED BY 'YourStrongPassword';
mysql> GRANT SELECT, INSERT, UPDATE, DELETE ON shop.* TO 'app_user'@'192.168.10.10';
mysql> SHOW GRANTS FOR 'app_user'@'192.168.10.10';
```
`shop` is an example database name.

Connect from another machine:
```sh
$ mysql -h SERVER_IP -u app_user -p
```
Remote connections also need MySQL to listen on the network (`bind-address` in `mysqld.cnf`) and the firewall to allow port 3306.

> `%` accepts logins from anywhere, which is risky for a powerful account like a DBA. Use a specific IP or range where you can.

---

### 4. MYSQL_CONFIG_EDITOR
This saves login details in a hidden file, so you can log in without typing a password.

- **File:** `.mylogin.cnf`, in the home folder of the Linux user who runs the command.
- **Protection:** it is obfuscated (scrambled), **not securely encrypted**. Anyone who can read the file can recover the password, so protect it like a password.
- **Login path:** a named group of saved details. `mysql` reads `client` and `mysql` automatically. Others must be named.

If you could read the file, it would look like this:
```ini
[client]
user = root
password = *****
host = localhost

[pro]
user = bob
password = *****
host = prodb01
```

Syntax:
```sh
mysql_config_editor set --login-path=NAME --host=HOST --user=USER --password
```
`--password` has no value after it. You are asked to type it.

#### Assignment: let Bob, the junior DBA, log in without a password
1. Log in to Linux as the user who will run `mysql`. Each Linux user has a separate file, so details saved as Linux root do not work for `sql`.
2. Save the details:
```sh
$ mysql_config_editor set --login-path=client --host=localhost --user=root --password
```
3. Check them. The password is shown as `*****`:
```sh
$ mysql_config_editor print --all
```
4. Log in with no password:
```sh
$ mysql
```

The course uses MySQL's `root` account here. On a real server, give Bob his own account (section 6 has an example) and save that instead.

`mysql_config_editor` does not test the password. If it is wrong, you only find out when you log in.

#### Add a second server
```sh
$ mysql_config_editor set --login-path=pro --host=prodb01 --user=bob --password
$ mysql --login-path=pro
```

#### Remove saved details
```sh
$ mysql_config_editor remove --login-path=pro
```

#### Fix: Access denied for a user you did not type
```
root@mysqldatabase:~# mysql --execute="SELECT @@hostname"
ERROR 1045 (28000): Access denied for user 'linus-system-engr'@'localhost' (using password: YES)
```
No user was given, so `mysql` used a saved one, and MySQL rejected it. Either the saved password is wrong, or that account does not exist in MySQL.

1. See which details `mysql` is using:
```sh
# mysql --print-defaults
# mysql_config_editor print --all
```
2. Replace them with a working account:
```sh
# mysql_config_editor set --login-path=client --host=localhost --user=root --password
```
Answer `y` if it asks to overwrite.

3. Test:
```sh
# mysql --execute="SELECT CURRENT_USER();"
```

If `--print-defaults` shows a user that `mysql_config_editor print --all` does not, look for it in `~/.my.cnf`.

To ignore the saved user just once, name another:
```sh
# mysql -u root -p
```

---

### 5. MYSQLADMIN AND --EXECUTE
Both run from Linux, so exit MySQL first. If you have not saved a login (section 4), add `-u root -p`.

#### mysqladmin
```sh
$ mysqladmin create employees
$ mysql --execute="SHOW DATABASES;"
$ mysqladmin drop employees
```
> `drop` permanently deletes the database and everything in it. It asks you to confirm with `y`.

Other useful ones:
```sh
$ mysqladmin status
$ mysqladmin processlist
$ mysqladmin ping
```

#### --execute
This runs SQL and returns to Linux. The short form is `-e`.
```sh
$ mysql -u root -p --execute="SELECT @@hostname, @@version; SELECT user, host FROM mysql.user;"
```
**Put one pair of quotes around all of the SQL.** With a quote in the wrong place, Linux shows `>` and waits for the closing quote. Press Ctrl+C and retype it.

Wrong, because the quotes close too early:
```
mysql --execute="SELECT @@hostname, @@version";SELECT user, host FROM mysql.user"
```

---

### 6. MYSQLIMPORT
`mysqlimport` loads a text file into a table. By default it expects a **tab** between columns and one row per line.

```
mysqlimport [options] database file1.txt [file2.txt ...]
```

Rules:
1. **The file name must match the table name.** `staff.txt` loads into the table `staff`.
2. **The database and table must already exist.** `mysqlimport` does not create them.
3. **The file must be in the folder set by `secure_file_priv`**, and the `mysql` user must be able to read it.

`secure_file_priv` values:

| Value | Meaning |
|---|---|
| A folder, such as `/var/lib/mysql-files/` | Files must be in that folder |
| Empty | Any folder is allowed (less secure) |
| `NULL` | File import and export are turned off |

It is read-only while MySQL is running.

#### Assignment: load staff.txt

The course does not give the contents of `staff.txt`, so this data is made up.

**Step 1. Create the file**
```sh
$ vim staff.txt
```
Press `i`, then type these rows with the **Tab key** between columns:
```
1	Alice	Mensah	HR	2024-01-15
2	Bob	Jones	Database	2025-03-01
3	Carla	Diaz	Finance	2023-09-20
4	David	Kim	IT	2022-06-10
```
Press `Esc`, then type `:wq` and Enter. Do not leave a blank line at the end.

Check for tabs, which appear as `^I`:
```sh
$ cat -A staff.txt
```

If vim inserts spaces instead, this creates the same file with real tabs:
```sh
$ printf '1\tAlice\tMensah\tHR\t2024-01-15\n2\tBob\tJones\tDatabase\t2025-03-01\n3\tCarla\tDiaz\tFinance\t2023-09-20\n4\tDavid\tKim\tIT\t2022-06-10\n' > staff.txt
```

**Step 2. Create the database and table**
```sh
$ mysql -u root -p
```
```sql
mysql> CREATE DATABASE employees;
mysql> USE employees;
mysql> CREATE TABLE staff (
         id INT PRIMARY KEY,
         first_name VARCHAR(50),
         last_name VARCHAR(50),
         department VARCHAR(50),
         hire_date DATE
       );
```

**Step 3. Create Bob's account**
```sql
mysql> CREATE USER 'bob'@'localhost' IDENTIFIED BY 'YourStrongPassword';
mysql> GRANT SELECT, INSERT, DELETE ON employees.* TO 'bob'@'localhost';
mysql> GRANT FILE, SESSION_VARIABLES_ADMIN ON *.* TO 'bob'@'localhost';
```
- `INSERT` adds rows. `DELETE` is only needed for `--replace` and `--delete`.
- `FILE` lets Bob load files that are on the server.
- `SESSION_VARIABLES_ADMIN` is also needed by `mysqlimport` in 8.4. Without it you get error 1227.

**Step 4. Find the import folder**
```sql
mysql> SELECT @@secure_file_priv;
mysql> exit
```
Ubuntu normally shows `/var/lib/mysql-files/`. If yours is different, use your folder in the next steps.

**Step 5. Copy the file and set permissions**
```sh
$ sudo cp staff.txt /var/lib/mysql-files/
$ sudo chown mysql:mysql /var/lib/mysql-files/staff.txt
$ sudo chmod 640 /var/lib/mysql-files/staff.txt
$ sudo ls -l /var/lib/mysql-files/
```

**Step 6. Load the data**
```sh
$ mysqlimport -u bob -p employees /var/lib/mysql-files/staff.txt
```
Expected output:
```
employees.staff: Records: 4  Deleted: 0  Skipped: 0  Warnings: 0
```

**Step 7. Check it**
```sh
$ mysql -u bob -p --execute="SELECT * FROM employees.staff;"
```

#### Useful options
| Option | What it does |
|---|---|
| `--fields-terminated-by=','` | Columns are separated by commas instead of tabs |
| `--ignore-lines=1` | Skips a header row |
| `--columns=a,b` | Says which table columns the file contains |
| `--replace` | Overwrites rows that have the same key |
| `--ignore` | Skips rows that have the same key |
| `--delete` | **Empties the table first**, then loads the file |

#### Errors
| Error | Cause and fix |
|---|---|
| `1290 ... --secure-file-priv` | The file is in the wrong folder. Repeat steps 4 and 5 |
| `1146 Table ... doesn't exist` | The file name does not match a table, or the table has not been created |
| `29 File ... not found (OS errno 13 - Permission denied)` | The `mysql` user cannot read the file. Repeat the `chown` |
| `1062 Duplicate entry` | The rows are already loaded. Use `--replace` or `--ignore` |
| `1265 Data truncated for column 'id'` | Usually spaces instead of tabs. Check with `cat -A` |
| `1262 ... more data than there were input columns` | The file has more columns than the table, or extra separators at the end of lines |
| `1227 Access denied; you need ... SESSION_VARIABLES_ADMIN` | Add the grant from step 3 |

---

### 7. PRACTICE WITH REAL DATA: NASA CMAPSS
This is simulated sensor data from jet engines. Each row is one engine during one flight cycle.

- Page: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data
- File: `CMAPSSData.zip`

| Files | Contents |
|---|---|
| `train_FD001.txt` to `train_FD004.txt` | Engines run until they fail |
| `test_FD001.txt` to `test_FD004.txt` | Engines stopped some time before failure |
| `RUL_FD001.txt` to `RUL_FD004.txt` | The cycles each test engine had left (Remaining Useful Life) |

This exercise uses the three FD001 files.

**It differs from staff.txt in two ways:**
1. Columns are separated by **spaces**, not tabs.
2. Each line has **extra spaces at the end**, which cause error 1262. Step 2 removes them.

The train and test files have 26 columns: engine number, cycle, 3 settings and 21 sensors. NASA's description numbers the last one "sensor measurement 26", but 26 is the column number, so it is sensor 21.

**Step 1. Get the files onto the server**

If the zip is on your computer, drag it into the MobaXterm file panel on the left. Or download it on the server:
```sh
$ sudo apt install -y unzip
$ wget https://data.nasa.gov/docs/legacy/CMAPSSData.zip
```
Then unzip it:
```sh
$ unzip CMAPSSData.zip -d CMAPSSData
$ cd CMAPSSData
$ ls
```
If you see another folder instead of the `.txt` files, `cd` into it.

**Step 2. Clean the files and put them in the import folder**
```sh
$ for f in train_FD001 test_FD001 RUL_FD001; do
    sed 's/[[:space:]]*$//' $f.txt | sudo tee /var/lib/mysql-files/$f.txt > /dev/null
  done
$ sudo sh -c 'chown mysql:mysql /var/lib/mysql-files/*FD001.txt'
$ sudo sh -c 'chmod 640 /var/lib/mysql-files/*FD001.txt'
```
Your original files are not changed.

**Step 3. Create the tables**

Log in with `mysql -u root -p`. Table names are case-sensitive on Linux, so keep the capitals.
```sql
CREATE DATABASE cmapss;
USE cmapss;

CREATE TABLE train_FD001 (
  unit_number INT,
  time_cycles INT,
  setting_1 DOUBLE, setting_2 DOUBLE, setting_3 DOUBLE,
  s1 DOUBLE,  s2 DOUBLE,  s3 DOUBLE,  s4 DOUBLE,  s5 DOUBLE,
  s6 DOUBLE,  s7 DOUBLE,  s8 DOUBLE,  s9 DOUBLE,  s10 DOUBLE,
  s11 DOUBLE, s12 DOUBLE, s13 DOUBLE, s14 DOUBLE, s15 DOUBLE,
  s16 DOUBLE, s17 DOUBLE, s18 DOUBLE, s19 DOUBLE, s20 DOUBLE,
  s21 DOUBLE,
  PRIMARY KEY (unit_number, time_cycles)
);

CREATE TABLE test_FD001 LIKE train_FD001;

CREATE TABLE RUL_FD001 (
  unit_number INT AUTO_INCREMENT PRIMARY KEY,
  rul INT
);
```
The RUL file has only one column, so `AUTO_INCREMENT` fills in the engine number from the row order.

**Step 4. Load the data**
```sh
$ mysqlimport -u root -p --fields-terminated-by=' ' cmapss /var/lib/mysql-files/train_FD001.txt /var/lib/mysql-files/test_FD001.txt
$ mysqlimport -u root -p --columns=rul cmapss /var/lib/mysql-files/RUL_FD001.txt
```
Expected output:
```
cmapss.train_FD001: Records: 20631  Deleted: 0  Skipped: 0  Warnings: 0
cmapss.test_FD001: Records: 13096  Deleted: 0  Skipped: 0  Warnings: 0
cmapss.RUL_FD001: Records: 100  Deleted: 0  Skipped: 0  Warnings: 0
```

**Step 5. Explore it**
```sql
mysql> USE cmapss;
mysql> SELECT COUNT(*) FROM train_FD001;
mysql> SELECT unit_number, time_cycles, s2, s3 FROM train_FD001 LIMIT 5;
```
Which engines lasted longest?
```sql
mysql> SELECT unit_number, MAX(time_cycles) AS life
       FROM train_FD001
       GROUP BY unit_number
       ORDER BY life DESC
       LIMIT 3;
```
```
+-------------+------+
| unit_number | life |
+-------------+------+
|          69 |  362 |
|          92 |  341 |
|          96 |  336 |
+-------------+------+
```

**Extra practice:** load FD002, FD003 and FD004 the same way, changing the number in the file and table names.
