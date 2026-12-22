## INSTALL PERCONA MYSQL 8.4 LTS (UBUNTU 26.04)

> **Before you start:** if MySQL or MariaDB is already installed, back up your data first. Percona Server replaces the existing server packages.

### INSTALLATION STEPS
STEP 1. INSTALL PREREQUISITES
```sh
sudo apt update
sudo apt install -y wget gnupg2 lsb-release
```

STEP 2. DOWNLOAD PERCONA REPOSITORY PACKAGE
```sh
wget https://repo.percona.com/apt/percona-release_latest.generic_all.deb
```

STEP 3. INSTALL PERCONA REPO PACKAGE LOCALLY

Keep the `./`, which tells `apt` to install the local file.
```sh
sudo apt install ./percona-release_latest.generic_all.deb
```

STEP 4. ENABLE REPO FOR PERCONA MySQL 8.4 LTS

Do not use `ps80` on Ubuntu 26.04 (resolute). Percona has no 8.0 server packages for it.
```sh
sudo percona-release setup -y ps-84-lts
sudo apt update
```

STEP 5. INSTALL MYSQL SERVER

Set the MySQL root password when prompted.
```sh
sudo apt install percona-server-server
```

STEP 6. ENABLE MYSQL SERVICE TO AUTO-START ON REBOOT

The service is named `mysql` on Ubuntu, not `mysqld`.
```sh
sudo systemctl enable mysql
```

STEP 7. START MYSQL SERVICE

Ubuntu normally starts it during installation. Running this again is harmless.
```sh
sudo systemctl start mysql
```

STEP 8. CHECK STATUS OF MYSQL SERVICE
```sh
systemctl status mysql
```

### VERIFICATION
The process is still named `mysqld`, even though the service is `mysql`.
```sh
pidof mysqld
sudo ss -ntlp | grep 3306
sudo lsof -u mysql
```

Log in and check the version:
```sh
mysql -u root -p -e "SELECT VERSION();"
```

If you left the root password blank during installation, use this instead:
```sh
sudo mysql -e "SELECT VERSION();"
```

### TROUBLESHOOTING
If you see `no installation candidate`, `Unable to locate package` or a 404 error, check your Ubuntu release and confirm that Percona supports it:
```sh
lsb_release -sc
```

If the service does not start, check the logs:
```sh
sudo journalctl -u mysql --no-pager -n 50
sudo tail -n 50 /var/log/mysql/error.log
```

### RED HAT TO UBUNTU REFERENCE
| Red Hat | Ubuntu |
|---|---|
| `percona-release-latest.noarch.rpm` | `percona-release_latest.generic_all.deb` |
| `yum localinstall file.rpm` | `apt install ./file.deb` |
| `yum install` | `apt install` |
| `mysqld.service` | `mysql.service` |
| `netstat -ntlp` | `ss -ntlp` |
