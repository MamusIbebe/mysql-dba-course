## MYSQL BASICS (UBUNTU, PERCONA SERVER 8.4)

Prompts used in this guide:
- `$` is the Linux terminal. Do not type the `$`.
- `mysql>` is inside MySQL. Do not type the `mysql>`.

---

### 1. LOG IN AND OUT
```sh
$ mysql -u root -p
```
`-u` is the user and `-p` asks for the password. If root still uses `auth_socket`, use `sudo mysql` instead.
```sql
mysql> exit
```

---

### 2. BASIC COMMANDS
| Command | What it does |
|---|---|
| `status` | Shows version, user, uptime and connection type |
| `system free -m` | Runs a Linux command from inside MySQL (here, memory in MB) |
| `source server.sql` | Runs the SQL commands saved in a file |
| `SHOW DATABASES;` | Lists the databases |
| `SELECT USER();` | Shows who you are logged in as |

`status`, `system` and `source` belong to the `mysql` client and do not need a `;`. SQL statements do.

Show the server's name, ID and version:
```sql
mysql> SELECT @@hostname, @@server_id, @@version;
```
`server_id` identifies the server in replication. The default is 1, and each server in a replication setup needs a different one.

---

### 3. CREATE AND RUN A SQL SCRIPT
This creates a script file. It does not create a new server.

1. Open the file in an editor:
```sql
mysql> system vi server.sql
```
2. Press `i` to start typing, then add:
```sql
SELECT @@hostname, @@server_id, @@version;
```
3. Press `Esc`, type `:wq` and press Enter to save and quit.
4. Run it:
```sql
mysql> source server.sql
```
MySQL looks for the file in the folder you were in when you started `mysql`. Use the full path if it is somewhere else, such as `source /home/sql/server.sql`.

You can also run it from Linux:
```sh
$ mysql -u root -p < server.sql
```

---

### 4. SET THE ADMIN PASSWORD
```sh
$ sudo mysql
```
```sql
mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'YourStrongPassword';
mysql> exit
```
From then on, log in with `mysql -u root -p`.

---

### 5. SECURE THE DATABASE
Set the root password first (section 4), or the script can get stuck asking for one.
```sh
$ sudo mysql_secure_installation
```
| Question | Answer |
|---|---|
| Set up password validation? | Optional. `y` rejects weak passwords |
| Change the root password? | `n` if you have just set it |
| Remove anonymous users? | `y` |
| Disallow root login remotely? | `y` |
| Remove test database? | `y` |
| Reload privilege tables? | `y` |

---

### 6. THE SOCKET FILE
A UNIX socket is a special file that lets programs on the **same machine** talk to MySQL without using the network. `mysql -u root -p` uses it by default. Remote connections use TCP port 3306.

| | Red Hat | Ubuntu |
|---|---|---|
| Socket | `/var/lib/mysql/mysql.sock` | `/var/run/mysqld/mysqld.sock` |
| Lock file | `/var/lib/mysql/mysql.sock.lock` | `/var/run/mysqld/mysqld.sock.lock` |

Check the location:
```sql
mysql> SELECT @@socket;
```
See the files:
```sh
$ sudo ls -la /var/run/mysqld/
```
| File | Purpose |
|---|---|
| `mysqld.sock` | The socket. Its size is always 0 because it is a connection point, not a data file |
| `mysqld.sock.lock` | Holds the process ID (PID) of the server using the socket |
| `mysqld.pid` | Also holds the server's PID |
| `mysqlx.sock` | Socket for the newer X Protocol |

The `s` at the start of `srwxrwxrwx` means "socket".

Compare the PIDs. All three should match:
```sh
$ pidof mysqld
$ sudo cat /var/run/mysqld/mysqld.sock.lock
$ sudo cat /var/run/mysqld/mysqld.pid
```
Use `pidof mysqld`, with the `d`. `mysqld` is the server and `mysql` is the client.

Confirm your connection type:
```sql
mysql> status
```
Look for `Connection: Localhost via UNIX socket`.

---

### 7. LAB: BREAK AND RESTORE THE SOCKET
> **Practice servers only.** New local connections fail until MySQL is restarted.

1. Exit MySQL, then delete only the socket file:
```sh
$ sudo rm -v /var/run/mysqld/mysqld.sock
```
2. Try to log in:
```sh
$ mysql -u root -p
```
Expected error:
```
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
```
3. Check the server. It is still running, and only the way in is missing:
```sh
$ pidof mysqld
$ systemctl status mysql
```
4. Optional: connect over TCP, which does not need the socket:
```sh
$ mysql -u root -p -h 127.0.0.1 -P 3306
```
5. Restart MySQL, which creates the socket again:
```sh
$ sudo systemctl restart mysql
$ sudo ls -la /var/run/mysqld/
$ mysql -u root -p
```
`systemctl status` only shows information. `restart` is what fixes the problem.

---

### 8. GLOBAL VARIABLES
System variables control how MySQL operates. Each one gets a value when the server starts, from the config files or a built-in default.

- **Global** values apply to the whole server.
- **Session** values apply only to your current connection.

View them:
```sql
mysql> SHOW GLOBAL VARIABLES;
mysql> SHOW GLOBAL VARIABLES LIKE 'max_connections';
mysql> SHOW GLOBAL VARIABLES LIKE 'max_connect%';
```
`%` is a wildcard that matches any characters.

Change one:
```sql
mysql> SET GLOBAL max_connections = 300;
mysql> SHOW GLOBAL VARIABLES LIKE 'max_connections';
```
`LIKE` only works with `SHOW`. `SET GLOBAL` needs the exact name and a value.

#### Do you need to log out and back in?
- **`max_connections`:** no. It is global only, so it changes immediately.
- **Variables that also have a session value, such as `wait_timeout`:** yes. Your current session keeps the old value, and new connections get the new one.

#### Will the change survive a restart?
| Method | Applies now | Survives a restart |
|---|---|---|
| `SET GLOBAL max_connections = 300;` | Yes | **No** |
| `SET PERSIST max_connections = 300;` | Yes | Yes |
| Edit `mysqld.cnf`, then restart | After the restart | Yes |

To undo `SET PERSIST`:
```sql
mysql> RESET PERSIST max_connections;
```
The running value stays the same until the next restart.

To use the config file, edit `/etc/mysql/mysql.conf.d/mysqld.cnf`:
```ini
[mysqld]
max_connections = 300
```
```sh
$ sudo systemctl restart mysql
```

#### Try it
1. Run `SET GLOBAL max_connections = 300;` and check the value.
2. Exit and run `sudo systemctl restart mysql`.
3. Log in and check again. It is back to its starting value (151 by default).
4. Repeat with `SET PERSIST`. This time it stays at 300.

---

### 9. SESSION VARIABLES
Session variables affect only **your current connection**. When you log in, MySQL copies the global values into your session. Changes you make are lost when you log out, and other users are not affected.

View them:
```sql
mysql> SHOW SESSION VARIABLES;
mysql> SHOW SESSION VARIABLES LIKE 'sql_mode';
```
Or use `@@` with the variable name:
```sql
mysql> SELECT @@sql_mode;
mysql> SELECT @@SESSION.sql_mode;
mysql> SELECT @@GLOBAL.sql_mode;
```
`@@sql_mode` shows the session value if there is one, otherwise the global value.

#### Example: sql_mode
`sql_mode` controls how strictly MySQL checks your SQL and data. The default in 8.4 is:
```
ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
```

1. Check the current value:
```sql
mysql> SHOW SESSION VARIABLES LIKE 'sql_mode';
```
2. Change it for this session:
```sql
mysql> SET SESSION sql_mode = 'NO_ENGINE_SUBSTITUTION';
Query OK, 0 rows affected (0.00 sec)
```
3. Compare the two values. Only the session one has changed:
```sql
mysql> SELECT @@SESSION.sql_mode, @@GLOBAL.sql_mode\G
```
`\G` shows the result vertically, which is easier to read. It replaces the `;`.

4. Log out, log back in and check again:
```sql
mysql> exit
```
```sh
$ mysql -u root -p
```
```sql
mysql> SHOW SESSION VARIABLES LIKE 'sql_mode';
```
The full default list is back, because the new session copied the global value.

> This example replaces the whole list, which turns strict mode off. MySQL may then shorten or adjust bad data with a warning instead of rejecting it. That is fine for practice, but avoid it on real data.

To go back to the global value without logging out:
```sql
mysql> SET SESSION sql_mode = DEFAULT;
```

#### Where can a variable be changed?
| Type | Example | How to change it |
|---|---|---|
| Global and session | `sql_mode`, `wait_timeout` | `SET SESSION` or `SET GLOBAL` |
| Global only | `max_connections` | `SET GLOBAL`. `SET SESSION` gives an error |
| Read-only while running | `port`, `datadir` | Config file or startup option, then restart |

#### Global and session compared
| | `SET GLOBAL` | `SET SESSION` |
|---|---|---|
| Affects | The whole server; for variables with a session value, new connections only | Your current connection only |
| Lasts until | MySQL restarts | You log out |
| Needs admin rights | Yes | Usually no |
