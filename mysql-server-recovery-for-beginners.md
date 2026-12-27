# How a MySQL Server Disappeared, and How It Was Fixed
A beginner-friendly project on MySQL administration and troubleshooting in Linux

## The story in one minute

A MySQL database was working normally on an Ubuntu server. Then one small package was installed, and the database stopped working.

- **What happened:** installing `mysql-client-core` made Ubuntu remove the Percona database server.
- **Why:** the two packages conflict, so they cannot be installed together.
- **What saved the day:** only the program was removed. The data files were still on the disk.
- **How it was fixed:** back up the files, reinstall Percona, then check that everything works.

## What this project covers

- Looking after a MySQL database server
- Running SQL commands and saving them in reusable scripts
- Finding information about the server
- Logging in without typing a password
- Fixing service and socket connection problems
- Finding out why Linux packages conflict
- Keeping the existing database files safe during a repair
- Reinstalling the server without unnecessary data loss
- Taking one tool out of a package without installing the whole package

## Before you start

Look at the prompt to see where you are.

| Prompt on screen | Where you are | Label in this guide |
|---|---|---|
| `sql@mysqldatabase:~$` | Linux | **In Linux** |
| `mysql>` | MySQL | **In MySQL** |

A `\` at the end of a line means the command continues on the next line. Copy all the lines together.

### Words used in this guide

| Word | Plain meaning |
|---|---|
| Server | The program that stores the data. Here it is Percona Server, a version of MySQL |
| Client | The program you type into. It talks to the server |
| Package | A bundle of software that Ubuntu can install |
| Conflict | Two packages that cannot be installed together |
| Service | A program that runs in the background |
| Socket | A special file that programs on the same machine use to reach MySQL |
| Log | A diary that a program keeps of what happened |
| Root cause | The real reason something broke |

### Tools used

| Tool | What it is for |
|---|---|
| Ubuntu Linux | The server's operating system |
| Percona Server 8.4 | The database server |
| MySQL | Running SQL and managing the database |
| APT | Installing and removing packages |
| DPKG | Looking inside packages |
| Systemd | Starting and stopping services |
| Journalctl | Reading system logs |
| InnoDB | The part of MySQL that stores data on disk |
| MobaXterm | Connecting to the server from another computer (SSH) |
| Vi | Editing text files |
| Bash | Typing Linux commands |

### The server

| Detail | Value |
|---|---|
| Operating system | Ubuntu Linux |
| Database server | Percona Server for MySQL |
| Version | 8.4.10-10 |
| Server name | mysqldatabase |
| Linux user | sql |
| Database administrator | root |
| MySQL port | 3306 |
| Data folder | /var/lib/mysql |
| Settings folder | /etc/mysql |
| Connection type | Local Unix socket |

---

# Part A. Everyday database work

## 1. Look around the database

**The idea:** log in, then ask the server about itself. None of these commands change anything.

Log in. **In Linux:**
```bash
mysql -u root -p
```

See the server's name and version. **In MySQL:**
```sql
SELECT @@hostname, @@version;
```

Add the server's ID, and give the columns friendlier names with `AS`:
```sql
SELECT @@hostname AS hostname,
       @@server_id AS id,
       @@version AS version;
```

See the databases:
```sql
SHOW DATABASES;
```

See the users, and where each one can connect from:
```sql
SELECT user, host FROM mysql.user;
```

See who you are logged in as:
```sql
SELECT USER(), CURRENT_USER();
```
`USER()` is the name you logged in with. `CURRENT_USER()` is the account MySQL matched you to.

## 2. Save SQL commands in a script

**The idea:** put commands you use often in a file, then run the file instead of retyping them.

**Step 1.** Open a new file. **In MySQL:**
```
system vi server.sql
```

**Step 2.** Press `i`, then type:
```sql
SELECT @@hostname, @@version;
```

**Step 3.** Press `Esc`, type `:wq` and press Enter to save.

**Step 4.** Run it. **In MySQL:**
```
source server.sql
```

A second script shows the server's ID number. **In MySQL:**
```
system vi server_id.sql
```
Put this in the file:
```sql
SELECT @@hostname AS hostname,
       @@server_id AS id;
```
Run it:
```
source server_id.sql
```

## 3. Run Linux commands from inside MySQL

**The idea:** put `system` in front of a Linux command, and you do not have to leave MySQL.

**In MySQL:**

| Type this | To see |
|---|---|
| `system free -m` | Memory, in MB |
| `system hostname` | The server's name |
| `system df -h` | Disk space |

This is useful because database problems are often really memory or disk problems.

## 4. Log in without typing a password

**The idea:** `mysql_config_editor` saves your login details, so you can type just `mysql`.

**Step 1.** Save the details. You are asked for the password. **In Linux:**
```bash
mysql_config_editor set \
--user=root \
--password \
--login-path=client
```

**Step 2.** Check what was saved. **In Linux:**
```bash
mysql_config_editor print
```
You should see:
```ini
[client]
user = "root"
password = *****
```

**Step 3.** Log in. **In Linux:**
```bash
mysql
```

The details are kept in this hidden file:
```text
~/.mylogin.cnf
```
> The password is scrambled, not fully secure. Keep the file private, and do not treat it as a safe place for secrets.

---

# Part B. The problem

## 5. What went wrong

After the Ubuntu MySQL client package was installed, nobody could connect. **In Linux:**
```bash
mysql
```
The error was:
```text
ERROR 2002 (HY000): Can't connect to local MySQL server
through socket '/var/run/mysqld/mysqld.sock' (2)
```

**In plain words:** "I looked for the door to MySQL, and it isn't there." The usual reason is that the server is not running.

**What it affected**
- Nobody could connect to the database.
- The MySQL service was unavailable.
- The socket file was missing.
- Existing database users could not log in.
- All database work had to stop.

## 6. Finding the cause, step by step

**The idea:** work like a detective. Ask one small question at a time, and let each answer lead to the next.

### Step 1. Is the service running?
**In Linux:**
```bash
sudo systemctl status mysql
```
Answer:
```text
Unit mysql.service could not be found.
```
The service was not just stopped. Linux did not know about it at all.

### Step 2. Does it have a different name?
**In Linux:**
```bash
sudo systemctl list-unit-files | \
grep -Ei 'mysql|mysqld|mariadb|percona'
```
This lists all services and keeps only those with a database name.

### Step 3. Is the server program running?
**In Linux:**
```bash
ps -ef | grep '[m]ysqld'
```
Nothing came back, so it was not running.

### Step 4. Are the programs on this machine?
**In Linux:**
```bash
which mysql
which mysqld
```
The client (`mysql`) was there. The server (`mysqld`, with a **d**) was not found.

### Step 5. Which packages are installed?
**In Linux:**
```bash
dpkg -l | grep -Ei 'mysql|percona|mariadb'
```

| Package | What it is | Status |
|---|---|---|
| mysql-client-core | Ubuntu's MySQL client | Installed |
| mysql-common | Shared files | Installed |
| **percona-server-server** | **The database server** | **Removed** |
| percona-server-common | Shared Percona files | Installed |
| percona-xtrabackup-84 | Backup tool | Installed |

The two letters at the start of each line show the status:
- `ii` means installed.
- `rc` means removed, but its settings files are still there.

This was the big clue: **the server package had been removed.**

### Step 6. What do the logs say?
**In Linux:**
```bash
sudo journalctl -u mysql --no-pager
```
The logs confirmed that the Percona service had been stopped.

### Step 7. What removed it?
APT keeps a history of everything it installs and removes. **In Linux:**
```bash
sudo cat /var/log/apt/history.log
```
To see only the commands and removals:
```bash
sudo grep -E 'Commandline:|Remove:|Purge:' \
/var/log/apt/history.log
```

## 7. The root cause

The history showed that this command:
```bash
sudo apt install mysql-client-core
```
> **Do not run this on a Percona server.** It is the command that caused the outage.

had removed these packages:
```text
percona-server-client
percona-server-server
```

**Why?** Ubuntu's client and Percona's client conflict. To install one, APT removed the other, and the Percona server went with it. With no server, there was nothing to connect to.

```mermaid
flowchart TD
    A[Percona database working] --> B[Ubuntu MySQL client installed]
    B --> C[The packages conflict]
    C --> D[Percona client removed]
    D --> E[Percona server removed]
    E --> F[Database service gone]
    F --> G[Socket file gone]
    G --> H[ERROR 2002]
    H --> I[Find the root cause]
    I --> J[Back up the files]
    J --> K[Reinstall Percona]
    K --> L[Check the database]
```

---

# Part C. The fix

## 8. Protect the data first

**The idea:** before repairing anything, check that the data is there and make a copy.

### Look at the data folder
**In Linux:**
```bash
sudo ls -lah /var/lib/mysql/
```
See how big it is:
```bash
sudo du -sh /var/lib/mysql/
```

Database files were still there, including:

| File type | What it is |
|---|---|
| InnoDB redo logs | Recent changes, used to recover after a crash |
| InnoDB doublewrite files | Spare copies that protect against half-written data |
| Binary logs | A record of data changes |
| Server UUID file | The server's unique ID |
| Temporary tablespace folders | Working space for InnoDB |

This was a good sign that recovery might be possible.

### Make a backup
> Make sure MySQL is **stopped** before you copy its files. A copy made while it is running may not work.

**Step 1.** Check that there is enough free space. **In Linux:**
```bash
df -h /var/lib/mysql
```

**Step 2.** Copy the data. **In Linux:**
```bash
sudo cp -a /var/lib/mysql \
/var/lib/mysql-backup-20261226
```
`-a` keeps the same owners and permissions. The number is the date.

**Step 3.** Copy the settings. **In Linux:**
```bash
sudo cp -a /etc/mysql \
/etc/mysql-backup-20261226
```

**Step 4.** Compare the sizes. The backup should be about as big as the original. **In Linux:**
```bash
sudo du -sh /var/lib/mysql*
```

> Having a copy does not prove that it works. You still need to check the database after the repair.

## 9. Put Percona back

**Step 1. See which versions are available.** **In Linux:**
```bash
apt-cache policy percona-server-server \
percona-server-client \
percona-server-common
```

**Step 2. Rehearse.** `--simulate` shows what would happen without changing anything. **In Linux:**
```bash
sudo apt install --simulate \
percona-server-server=8.4.10-10-1.resolute \
percona-server-client=8.4.10-10-1.resolute \
percona-server-common=8.4.10-10-1.resolute
```

| Action | Packages |
|---|---:|
| Installing | 2 |
| Removing | 1 |
| Upgrading | 0 |

This was the expected result: the Percona packages would come back, and the conflicting Ubuntu client would go.

**Step 3. Do it for real.** It is the same command without `--simulate`. **In Linux:**
```bash
sudo apt install \
percona-server-server=8.4.10-10-1.resolute \
percona-server-client=8.4.10-10-1.resolute \
percona-server-common=8.4.10-10-1.resolute
```

**Step 4. Start the service.** **In Linux:**
```bash
sudo systemctl start mysql
sudo systemctl enable mysql
sudo systemctl status mysql
```
- `start` turns it on now.
- `enable` makes it start whenever the server boots.
- `status` shows whether it is working. Look for `active (running)`. Press `q` if you need to get back to the prompt.

**Step 5. Log in.** **In Linux:**
```bash
mysql -u root -p
```

**Step 6. Check that your data is there.** **In MySQL:**
```sql
SHOW DATABASES;

SELECT user, host FROM mysql.user;

SELECT @@hostname, @@server_id, @@version;
```

## 10. Stop it happening again

**The idea:** `--no-remove` tells APT, "If you need to remove anything, stop."

Rehearse it. **In Linux:**
```bash
sudo apt install --simulate --no-remove mysql-client-core
```
Then the real command, with the same protection:
```bash
sudo apt install --no-remove mysql-client-core
```
APT refused, which is exactly what we want:
```text
Error: Packages need to be removed but remove is disabled.
```

> Always keep `--no-remove` in this command. Without it, APT can remove the server again.

### Check for conflicts before installing
**In Linux:**
```bash
apt-cache show mysql-client-core | \
grep -E '^(Depends|Conflicts|Breaks|Replaces):'
```
```bash
apt-cache show percona-server-client | \
grep -E '^(Depends|Conflicts|Breaks|Replaces):'
```
```bash
apt-cache depends percona-server-server
```

| Word | Meaning |
|---|---|
| Depends | Needs this package to work |
| Conflicts | Cannot be installed together with this package |
| Breaks | Would stop this package from working |
| Replaces | Takes over files from this package |

## 11. Get back the missing tool

**The problem:** after Percona was restored, `mysql_config_editor` (section 4) was missing. Installing `mysql-client-core` would bring back the conflict.

**The idea:** download the package without installing it, and take out only the one tool. It is like taking one item out of a box without moving the whole box in.

**Step 1.** Make a folder and download the package. `download` does not install it. **In Linux:**
```bash
mkdir -p ~/mysql-tools
cd ~/mysql-tools
apt download mysql-client-core
```

**Step 2.** Check that the tool is inside. **In Linux:**
```bash
dpkg-deb -c mysql-client-core_*.deb | \
grep mysql_config_editor
```

**Step 3.** Unpack it into a folder called `extracted`. **In Linux:**
```bash
dpkg-deb -x mysql-client-core_*.deb extracted
```

**Step 4.** Check that it has everything it needs. **In Linux:**
```bash
ldd extracted/usr/bin/mysql_config_editor
```
If any line says `not found`, something is missing and the tool will not work.

**Step 5.** Test it. **In Linux:**
```bash
./extracted/usr/bin/mysql_config_editor print
```

**Step 6.** If it works, copy it to where Linux looks for programs. **In Linux:**
```bash
sudo install -m 755 \
extracted/usr/bin/mysql_config_editor \
/usr/local/bin/mysql_config_editor
```

**Step 7.** Check that Linux can find it. **In Linux:**
```bash
which mysql_config_editor
```

**Step 8.** Save your login and test it. **In Linux:**
```bash
mysql_config_editor set \
--user=root \
--password \
--login-path=client
```
```bash
mysql_config_editor print
```
```bash
mysql
```

> APT does not know about a tool copied by hand, so it will not get automatic updates. You have to update it yourself.

---

# Part D. Wrapping up

## 12. Safety rules to remember

**Passwords**
- Never put database passwords on GitHub.
- Never commit files that contain login details.
- On real servers, give each person or app its own account with only the access it needs.

**Backups**
- Back up the database files before a repair.
- Limit who can open the backup folders.
- Check that the data is correct after a repair.

**Packages**
- Check what a package needs before you install it.
- Rehearse with `--simulate` on important servers.
- Do not purge packages unless you have to. Purging also deletes settings.
- Do not mix MySQL packages from Ubuntu and Percona.

### Files to keep off GitHub
Put this in a file called `.gitignore`:
```gitignore
.mylogin.cnf
.my.cnf
.env
*.pem
*.key
*.deb
*.log
*.sql.gz
backups/
mysql-tools/
extracted/
```

## 13. What was done

| Activity | Status |
|---|---|
| SQL queries about the server | Completed |
| Reusable SQL scripts | Practiced |
| Socket error investigation | Completed |
| Service troubleshooting | Completed |
| APT history check | Completed |
| Finding the root cause | Completed |
| Checking the existing database files | Completed |
| Restoring the Percona packages | Performed |
| Testing APT removal protection | Successfully tested |
| Separate copy of `mysql_config_editor` | Pending final validation |
| Full check of the database | Pending confirmation |

## 14. Skills demonstrated

- **Linux:** systems administration, service management, log analysis, package dependency management
- **Database:** MySQL and Percona Server administration, SQL scripting, backup and recovery, authentication, Unix socket troubleshooting
- **Working practice:** incident management, production support troubleshooting, root cause analysis, change management, security best practices

## 15. Lessons learned

1. **A small install can have a big effect.** Installing a client tool removed the whole database server.
2. **Read what APT says before you press Y.** Look for the list of packages to be removed.
3. **Work in order.** Rehearsals, removal protection, logs, package history and backups make problems easier to solve.
4. **Know which thing you are dealing with.** The client, the server, your Linux user and your database user are four different things.

## What to try next

- Check MySQL's health automatically with Bash and Python
- Schedule backups with Percona XtraBackup
- Set up replication, which keeps a live copy on another server
- Watch the server with Prometheus and Grafana
- Monitor database performance
- Automate the recovery steps
- Use roles to control who can do what
- Set up secure remote connections

## Read more

- [Percona Server for MySQL 8.4](https://docs.percona.com/percona-server/8.4/)
- [MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)
- [MySQL Configuration Editor](https://dev.mysql.com/doc/refman/8.4/en/mysql-config-editor.html)
- [Ubuntu Package Management](https://documentation.ubuntu.com/server/how-to/software/package-management/)
- [Debian Package Relationships](https://www.debian.org/doc/debian-policy/ch-relationships.html)

## Author

Linux Systems Administrator | Production Support Engineer

Focused on Linux infrastructure, database administration, cloud computing, automation, infrastructure reliability, and technical troubleshooting.
