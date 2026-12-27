# MySQL for Beginners: Users, Logins and Loading Data
A step-by-step guide for Ubuntu with Percona Server 8.4

## Before you start

You type commands in two places. **Look at the prompt to see where you are.**

| Prompt on screen | Where you are | Label in this guide |
|---|---|---|
| `sql@mysqldatabase:~$` | Linux | **In Linux** |
| `mysql>` | MySQL | **In MySQL** |
| `->` | MySQL, waiting for you to finish | Type `;` and press Enter, or press Ctrl+C to cancel |

- To go from Linux into MySQL: `mysql -u root -p`
- To go from MySQL back to Linux: `exit`
- Every command here is ready to copy. The prompt is not included.
- End SQL commands with `;`.
- When you type a password, nothing appears on screen. That is normal.

**Words used in this guide**

| Word | Meaning |
|---|---|
| Server | The MySQL program that stores your data |
| Database | A filing cabinet |
| Table | One drawer in the cabinet |
| Column | One blank on the form, such as "first name" |
| Row | One completed form |
| Privilege | Permission to do something |

**Contents**
1. Look around with SHOW
2. The databases MySQL comes with
3. Users and where they connect from
4. Log in without typing a password
5. Run MySQL tasks from Linux
6. Load a file into a table (the staff.txt assignment)
7. Practice with real data from NASA

---

## Part 1. Look around with SHOW

**The idea:** `SHOW` lets you look without changing anything, so it is safe to experiment with.

### Commands that work anywhere
**In MySQL:**

| Type this | To see |
|---|---|
| `SHOW DATABASES;` | All the databases you can access |
| `SHOW ENGINES;` | Storage engines, the parts that save data to disk. InnoDB is the normal one |
| `SHOW PROCESSLIST;` | Who is connected and what they are running |
| `SHOW BINARY LOGS;` | Binary logs, the files where MySQL records data changes |
| `SHOW BINLOG EVENTS LIMIT 10;` | The first 10 entries in the first binary log |
| `SHOW ERRORS;` | Errors from your last command |
| `SHOW WARNINGS;` | Errors, warnings and notes from your last command |

### Commands that need a database first
Choose a database with `USE`. If you forget, you get `No database selected`.

**In MySQL:**
```sql
USE sys;
SHOW TABLES;
```

| Type this | To see |
|---|---|
| `SHOW TABLES;` | The tables in this database |
| `SHOW TABLES LIKE '%view%';` | Only names containing "view". `%` means "anything" |
| `SHOW TRIGGERS;` | Actions that run by themselves when a table changes |
| `SHOW EVENTS;` | Jobs that run on a schedule |
| `SELECT DATABASE();` | Which database you are in now |

An empty result (`Empty set`) is not an error. It means there is nothing to show.

### See how something was made
`SHOW CREATE` needs the name of the thing you are asking about.

**In MySQL:**
```sql
SHOW CREATE DATABASE sys;
SHOW CREATE TABLE mysql.server_cost\G
SHOW CREATE USER 'root'@'localhost'\G
```
`\G` prints the result down the page, which is easier to read. It replaces the `;`.

### Check yourself
- Which command shows who is connected?
- What must you type before `SHOW TABLES;`?

---

## Part 2. The databases MySQL comes with

**The idea:** MySQL creates some databases for its own use. Look at them freely, but **do not delete them or edit their tables**. MySQL needs them to run.

| Database | Think of it as | What it holds |
|---|---|---|
| `information_schema` | The index | A list of every database, table and column |
| `mysql` | The staff office | User accounts, privileges and server settings |
| `performance_schema` | The security cameras | Detailed measurements of what the server is doing now |
| `sys` | The summary report | The same measurements, made easier to read |
| `test` | The scrap paper | A practice area in older versions. Current versions do not create it, and `mysql_secure_installation` removes it if it exists |

### The four steps for exploring any database
1. `USE database_name;` to go in
2. `SHOW TABLES;` to see the tables
3. `DESC table_name;` to see a table's columns
4. `SELECT * FROM table_name LIMIT 10;` to see the first 10 rows

`DESC` is short for `DESCRIBE`. `*` means "all columns".

### Try it: information_schema
**In MySQL:**
```sql
USE information_schema;
SHOW TABLES;
DESCRIBE engines;
SELECT engine, support FROM engines;
DESCRIBE processlist;
SELECT id, user, db, time FROM processlist;
```
You should see about 78 tables in MySQL 8.4, and Percona adds some more. If your course says 60, it used another version.

### Try it: mysql
**In MySQL:**
```sql
USE mysql;
SHOW TABLES;
DESC user;
SELECT user, host FROM user;
SELECT * FROM server_cost;
```
The table is called `user`, not `users`. Accounts such as `mysql.sys` and `mysql.session` belong to MySQL, so leave them alone.

### Try it: performance_schema
**In MySQL:**
```sql
USE performance_schema;
SHOW TABLES;
SELECT * FROM file_instances LIMIT 10;
```

### Try it: sys
**In MySQL:**
```sql
USE sys;
SHOW TABLES;
SELECT * FROM host_summary\G
```

### Each table lives in one database
After `USE`, MySQL only looks in that database. To look in another one without switching, write `database.table`.

**In MySQL:**
```sql
SELECT * FROM performance_schema.file_instances LIMIT 10;
SELECT user, host FROM mysql.user;
```

If you name the wrong database, MySQL cannot find the table:
```
ERROR 1146 (42S02): Table 'mysql.file_instances' doesn't exist
```

| Table | Lives in |
|---|---|
| `file_instances` | `performance_schema` |
| `server_cost` | `mysql` |
| `host_summary` | `sys` |

### Check yourself
- Which database holds the user accounts?
- How would you see the columns of a table called `user`?

---

## Part 3. Users and where they connect from

**The idea:** a MySQL account has two parts, **who** you are and **where** you connect from:
```
'user'@'host'
```
So `'bob'@'localhost'` means "Bob, connecting from the MySQL machine itself".

| Example | Can connect from |
|---|---|
| `'root'@'localhost'` | The MySQL machine only |
| `'app_user'@'webserver01'` | The machine named webserver01 |
| `'app_user'@'192.168.10.10'` | That one IP address |
| `'app_user'@'192.168.10.%'` | Any address starting with 192.168.10 |
| `'dba'@'%'` | Anywhere |

**Two things that catch people out**
- `'bob'@'localhost'` and `'bob'@'%'` are two different accounts, each with its own password and privileges.
- Usernames are case-sensitive. `Bob` and `bob` are different users.

### See the accounts
**In MySQL:**
```sql
USE mysql;
SHOW TABLES;
DESC user;
SELECT user, host FROM user;
SELECT CURRENT_USER();
```
The last line shows which account you are using.

### Create an account
`shop` is only an example database name. Replace `YourStrongPassword` with your own.

**In MySQL:**
```sql
CREATE USER 'app_user'@'192.168.10.10' IDENTIFIED BY 'YourStrongPassword';
GRANT SELECT, INSERT, UPDATE, DELETE ON shop.* TO 'app_user'@'192.168.10.10';
SHOW GRANTS FOR 'app_user'@'192.168.10.10';
```
1. `CREATE USER` makes the account. It cannot do anything useful yet.
2. `GRANT` gives it privileges. `shop.*` means "every table in shop".
3. `SHOW GRANTS` shows what it is allowed to do.

### Connect from another machine
**In Linux, on the other machine:**
```sh
mysql -h SERVER_IP -u app_user -p
```
Replace `SERVER_IP` with the MySQL machine's address. `-h` means host. This also needs MySQL to listen on the network (the `bind-address` setting in `mysqld.cnf`) and the firewall to allow port 3306.

> **Be careful with `%`.** It accepts logins from anywhere, which is risky for a powerful account such as a DBA. Use one IP address or a range where you can.

### Check yourself
- What does `localhost` mean?
- Where can `'dba'@'%'` connect from?

---

## Part 4. Log in without typing a password

**The idea:** `mysql_config_editor` saves your login details in a hidden file, so you can type just `mysql` and go straight in.

- **The file** is `.mylogin.cnf`, in your Linux home folder. Each Linux user has their own.
- **It is scrambled, not securely encrypted.** Anyone who can read the file can recover the password, so protect it like a password.
- **A login path** is a name for one set of saved details. `mysql` uses the ones named `client` and `mysql` automatically. You must ask for any others by name.

You cannot open the file and read it normally. If you could, it would look like this:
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

The command always follows this pattern:
```
mysql_config_editor set --login-path=NAME --host=HOST --user=USER --password
```
Do not type your password in the command. Leave `--password` as it is, and you will be asked for it.

### Assignment: let Bob, the junior DBA, log in without a password

**Step 1.** Log in to Linux as the person who will use it. Details saved as Linux root do not work for the user `sql`.

**Step 2.** Save the details. **In Linux:**
```sh
mysql_config_editor set --login-path=client --host=localhost --user=root --password
```

**Step 3.** Check what was saved. **In Linux:**
```sh
mysql_config_editor print --all
```
The password appears as `*****`.

**Step 4.** Log in with no password. **In Linux:**
```sh
mysql
```
You should go straight to the `mysql>` prompt.

The course uses MySQL's `root` account here. On a real server, give Bob his own account (Part 6 shows how) and save that instead.

> The tool does not test your password. If you mistype it, you only find out when you try to log in.

### Save a second server
**In Linux:**
```sh
mysql_config_editor set --login-path=pro --host=prodb01 --user=bob --password
mysql --login-path=pro
```
The first line saves it under the name `pro`. The second line uses it.

### Remove saved details
**In Linux:**
```sh
mysql_config_editor remove --login-path=pro
```

### Fix: "Access denied" for a user you did not type
```
ERROR 1045 (28000): Access denied for user 'linus-system-engr'@'localhost' (using password: YES)
```
**Why it happens:** you did not name a user, so `mysql` used a saved one, and MySQL rejected it. Either the saved password is wrong, or that account does not exist in MySQL.

**Step 1.** See what is saved. **In Linux:**
```sh
mysql --print-defaults
mysql_config_editor print --all
```

**Step 2.** Save a working login over it. Answer `y` if it asks to overwrite. **In Linux:**
```sh
mysql_config_editor set --login-path=client --host=localhost --user=root --password
```

**Step 3.** Test it. **In Linux:**
```sh
mysql --execute="SELECT CURRENT_USER();"
```

If the first command in step 1 shows a user that the second does not, look for it in the file `~/.my.cnf`.

To ignore the saved user just once, name another. **In Linux:**
```sh
mysql -u root -p
```

### Check yourself
- Is the saved password securely encrypted?
- Which login path does `mysql` use automatically?

---

## Part 5. Run MySQL tasks from Linux

**The idea:** you can do quick jobs without going into MySQL first. If you have not saved a login (Part 4), add `-u root -p` to these commands.

### mysqladmin: create or delete a database
**In Linux:**
```sh
mysqladmin create employees
mysql --execute="SHOW DATABASES;"
```
You should see `employees` in the list.

To delete it, **in Linux:**
```sh
mysqladmin drop employees
```
> **`drop` permanently deletes the database and everything in it.** It asks you to confirm with `y`. Do not run it if you want to keep your data.

Safe commands that only show information, **in Linux:**
```sh
mysqladmin status
mysqladmin processlist
mysqladmin ping
```
`ping` replies `mysqld is alive` if the server is running.

### --execute: run SQL and come straight back
**In Linux:**
```sh
mysql -u root -p --execute="SELECT @@hostname, @@version; SELECT user, host FROM mysql.user;"
```
The short form of `--execute` is `-e`.

**Put one pair of quotes around all of the SQL.** This is wrong, because the quotes close too early:
```
mysql --execute="SELECT @@hostname, @@version";SELECT user, host FROM mysql.user"
```
If Linux shows `>`, it is waiting for a closing quote. Press Ctrl+C and type the command again.

### Check yourself
- Which command permanently deletes a database?
- What does a `>` prompt mean in Linux?

---

## Part 6. Load a file into a table

**The idea:** instead of typing hundreds of rows, you put them in a text file and `mysqlimport` loads them all at once. It is a **Linux** command.

```
mysqlimport [options] database file1.txt [file2.txt ...]
```
The parts in `[ ]` are optional.

### Three rules
1. **The file name must match the table name.** `staff.txt` loads into the table `staff`.
2. **The database and table must already exist.** `mysqlimport` does not create them.
3. **The file must be in the folder MySQL allows,** and MySQL must have permission to read it.

### Which folder is allowed?
A setting called `secure_file_priv` decides:

| Value | Meaning |
|---|---|
| A folder, such as `/var/lib/mysql-files/` | Files must be in that folder |
| Empty | Any folder is allowed (less secure) |
| `NULL` | Loading files is turned off |

You cannot change it while MySQL is running.

### What the file must look like
- One row per line.
- **One** Tab between columns. Two Tabs create an extra empty column, even if it looks neater.
- No headings, `=====` lines or blank lines.

### Assignment: load staff.txt
The course does not give the contents of `staff.txt`, so these people are made up.

**Step 1. Create the file**

**In Linux:**
```sh
printf '1\tAlice\tMensah\tHR\t2024-01-15\n2\tBob\tJones\tDatabase\t2025-03-01\n3\tCarla\tDiaz\tFinance\t2023-09-20\n4\tDavid\tKim\tIT\t2022-06-10\n' > staff.txt
```
In this command, `\t` means Tab and `\n` means new line. `> staff.txt` saves the result, replacing anything already in the file.

To type it yourself instead, run `vim staff.txt`, press `i`, enter the rows below with the **Tab key** between columns, then press `Esc`, type `:wq` and press Enter:
```
1	Alice	Mensah	HR	2024-01-15
2	Bob	Jones	Database	2025-03-01
3	Carla	Diaz	Finance	2023-09-20
4	David	Kim	IT	2022-06-10
```

Check it, **in Linux:**
```sh
cat -A staff.txt
```
Each Tab appears as `^I`, and each line ends with `$`. The first line should be:
```
1^IAlice^IMensah^IHR^I2024-01-15$
```

**Step 2. Create the database and table**

**In Linux:**
```sh
mysql -u root -p
```
**In MySQL:**
```sql
CREATE DATABASE employees;
USE employees;
CREATE TABLE staff (
  id INT PRIMARY KEY,
  first_name VARCHAR(50),
  last_name VARCHAR(50),
  department VARCHAR(50),
  hire_date DATE
);
```
- `INT` is a whole number, `VARCHAR(50)` is text up to 50 characters, and `DATE` is a date.
- `PRIMARY KEY` means every row needs its own unique `id`.
- If it says `database exists` or `already exists`, that part is already done. Carry on.

**Step 3. Create Bob's account**

Type `bob` in lowercase. **In MySQL:**
```sql
CREATE USER 'bob'@'localhost' IDENTIFIED BY 'YourStrongPassword';
GRANT SELECT, INSERT, DELETE ON employees.* TO 'bob'@'localhost';
GRANT FILE, SESSION_VARIABLES_ADMIN ON *.* TO 'bob'@'localhost';
```

| Privilege | Why Bob needs it |
|---|---|
| `SELECT` | To view rows |
| `INSERT` | To add rows |
| `DELETE` | Only for the `--replace` and `--delete` options |
| `FILE` | To load files that are on the server |
| `SESSION_VARIABLES_ADMIN` | `mysqlimport` needs it in 8.4. Without it you get error 1227 |

**Step 4. Find the allowed folder**

**In MySQL:**
```sql
SELECT @@secure_file_priv;
exit
```
Ubuntu normally shows `/var/lib/mysql-files/`. If yours is different, use your folder in the next steps.

**Step 5. Copy the file there**

**In Linux:**
```sh
sudo cp staff.txt /var/lib/mysql-files/
sudo chown mysql:mysql /var/lib/mysql-files/staff.txt
sudo chmod 640 /var/lib/mysql-files/staff.txt
sudo ls -l /var/lib/mysql-files/
```
1. `cp` copies the file.
2. `chown` makes MySQL its owner.
3. `chmod 640` lets MySQL read it and keeps other users out.
4. `ls -l` lists the folder, so you can check that the file is there.

**If you change `staff.txt` later, repeat this step.** MySQL reads the copy, not your original.

**Step 6. Load it**

**In Linux:**
```sh
mysqlimport -u bob -p employees /var/lib/mysql-files/staff.txt
```
You should see:
```
employees.staff: Records: 4  Deleted: 0  Skipped: 0  Warnings: 0
```

**Step 7. Look at your data**

**In Linux:**
```sh
mysql -u bob -p --execute="SELECT * FROM employees.staff;"
```
You should see four people.

### Options you can add
| Option | What it does |
|---|---|
| `--fields-terminated-by=','` | The file uses commas instead of Tabs |
| `--ignore-lines=1` | Skips a heading on the first line |
| `--columns=a,b` | Says which columns the file contains |
| `--replace` | Overwrites rows that have the same key |
| `--ignore` | Skips rows that have the same key |
| `--delete` | **Empties the table first**, then loads the file |

### If something goes wrong
| Error | What it means | What to do |
|---|---|---|
| `1045 Access denied` | Wrong username or password | Check that `bob` is lowercase, then the password |
| `13 Can't get stat ... No such file` | The file is not in the folder | Do step 5 |
| `29 File ... not found (... Permission denied)` | MySQL is not allowed to read the file | Repeat the `chown` line in step 5 |
| `1290 ... --secure-file-priv` | The file is in the wrong folder | Do steps 4 and 5 |
| `1146 Table ... doesn't exist` | No table matches the file name | Do step 2, or rename the file |
| `1062 Duplicate entry` | Those rows are already loaded | Nothing, or add `--replace` or `--ignore` |
| `1265 Data truncated for column 'id'` | Usually spaces instead of Tabs | Check with `cat -A`, fix the file, repeat step 5 |
| `1262 ... more data than there were input columns` | Too many columns, or extra separators at the end of lines | Check with `cat -A` for doubled or trailing `^I` |
| `1227 Access denied; you need ... SESSION_VARIABLES_ADMIN` | Bob is missing a privilege | Run the last `GRANT` line in step 3 |

### Check yourself
- Your file is `cars.txt`. What must the table be called?
- Is `mysqlimport` typed in Linux or in MySQL?

---

## Part 7. Practice with real data from NASA

**The idea:** this is the same job as Part 6 with a bigger file. CMAPSS is simulated sensor data from jet engines. Each row is one engine during one flight cycle.

- Page: https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data
- File: `CMAPSSData.zip`

| Files | What they hold |
|---|---|
| `train_FD001.txt` to `train_FD004.txt` | Engines run until they fail |
| `test_FD001.txt` to `test_FD004.txt` | Engines stopped some time before they fail |
| `RUL_FD001.txt` to `RUL_FD004.txt` | How many cycles each test engine had left. RUL means Remaining Useful Life |

We use only the three FD001 files.

**What is different from staff.txt**
1. Columns are separated by **spaces**, not Tabs.
2. Each line has **extra spaces at the end**, which cause error 1262. Step 2 removes them.

The train and test files have 26 columns: engine number, cycle, 3 settings and 21 sensors. NASA's description calls the last one "sensor measurement 26", but 26 is the column number. It is sensor 21.

**Step 1. Get the files onto the server**

If the zip is on your computer, drag it into the MobaXterm file panel on the left. Otherwise download it, **in Linux:**
```sh
wget https://data.nasa.gov/docs/legacy/CMAPSSData.zip
```
Then unzip it, **in Linux:**
```sh
sudo apt install -y unzip
unzip CMAPSSData.zip -d CMAPSSData
cd CMAPSSData
ls
```
You should see the `.txt` files. If you see another folder instead, `cd` into it.

**Step 2. Clean the files and copy them to the allowed folder**

Copy this whole block at once. **In Linux:**
```sh
for f in train_FD001 test_FD001 RUL_FD001; do
  sed 's/[[:space:]]*$//' $f.txt | sudo tee /var/lib/mysql-files/$f.txt > /dev/null
done
sudo sh -c 'chown mysql:mysql /var/lib/mysql-files/*FD001.txt'
sudo sh -c 'chmod 640 /var/lib/mysql-files/*FD001.txt'
```
The first three lines take each file, remove the spaces at the end of every line, and save a clean copy in MySQL's folder. The last two set the owner and permissions, as in Part 6. Your original files are not changed.

**Step 3. Create the tables**

**In Linux:**
```sh
mysql -u root -p
```
Table names are case-sensitive on Linux, so keep the capital letters. `DOUBLE` is a number with decimals. **In MySQL:**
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
exit
```
- `LIKE train_FD001` makes a second, empty table with the same columns.
- The RUL file has only one column, so `AUTO_INCREMENT` numbers the engines 1, 2, 3 and so on for you.

**Step 4. Load the data**

**In Linux:**
```sh
mysqlimport -u root -p --fields-terminated-by=' ' cmapss /var/lib/mysql-files/train_FD001.txt /var/lib/mysql-files/test_FD001.txt
mysqlimport -u root -p --columns=rul cmapss /var/lib/mysql-files/RUL_FD001.txt
```
You should see:
```
cmapss.train_FD001: Records: 20631  Deleted: 0  Skipped: 0  Warnings: 0
cmapss.test_FD001: Records: 13096  Deleted: 0  Skipped: 0  Warnings: 0
cmapss.RUL_FD001: Records: 100  Deleted: 0  Skipped: 0  Warnings: 0
```

**Step 5. Ask questions about the data**

Go back in with `mysql -u root -p`. How many rows are there, and what do they look like? **In MySQL:**
```sql
USE cmapss;
SELECT COUNT(*) FROM train_FD001;
SELECT unit_number, time_cycles, s2, s3 FROM train_FD001 LIMIT 5;
```

Which three engines lasted longest? **In MySQL:**
```sql
SELECT unit_number, MAX(time_cycles) AS life
FROM train_FD001
GROUP BY unit_number
ORDER BY life DESC
LIMIT 3;
```
In plain words: for each engine, find its highest cycle number, call it "life", sort from longest to shortest, and show the top 3.

You should see:
```
+-------------+------+
| unit_number | life |
+-------------+------+
|          69 |  362 |
|          92 |  341 |
|          96 |  336 |
+-------------+------+
```

**Extra practice:** load FD002, FD003 and FD004 the same way. Change the number in the file names and table names.

---

## Answers

| Part | Answers |
|---|---|
| 1 | `SHOW PROCESSLIST;` / `USE database_name;` |
| 2 | `mysql` / `DESC user;` |
| 3 | The MySQL machine itself / Anywhere |
| 4 | No, only scrambled / `client` (and `mysql`) |
| 5 | `mysqladmin drop` / A quote was not closed |
| 6 | `cars` / Linux |
