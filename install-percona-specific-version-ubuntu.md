## INSTALL SPECIFIC VERSION OF PERCONA SERVER (UBUNTU 26.04)

> **Before you start:** if MySQL, MariaDB or Percona Server is already installed, back up your data first.
>
> The original Red Hat guide installs 8.0.26. Percona has no 8.0 packages for Ubuntu 26.04 (resolute), so this guide uses 8.4 LTS.

### INSTALLATION STEPS
STEP 1. DOWNLOAD PERCONA REPOSITORY PACKAGE

Skip steps 1 and 2 if `percona-release` is already installed.
```sh
sudo apt update
sudo apt install -y wget gnupg2 lsb-release
wget https://repo.percona.com/apt/percona-release_latest.generic_all.deb
```

STEP 2. INSTALL PERCONA REPO PACKAGE LOCALLY
```sh
sudo apt install ./percona-release_latest.generic_all.deb
```

STEP 3. ENABLE REPOS FOR PERCONA SERVER 8.4 AND XTRABACKUP 8.4

Run them in this order. `setup` disables other Percona repos, while `enable` adds one.
```sh
sudo percona-release setup -y ps-84-lts
sudo percona-release enable pxb-84-lts
sudo apt update
```

STEP 4. LIST THE AVAILABLE VERSIONS
```sh
apt-cache madison percona-server-server
apt-cache madison percona-xtrabackup-84
```
The version is the second column. Only versions listed here can be installed with `apt`.

STEP 5. SET ENVIRONMENT VARIABLES

These values are examples. Replace them with the full versions shown in step 4, including the ending such as `-1.resolute`.
```sh
VERSION=8.4.10-10-1.resolute
BACKUP_VERSION=8.4.0-6-1.resolute
echo $VERSION
echo $BACKUP_VERSION
```
The variables only last for the current terminal session.

STEP 6. PREVIEW THE INSTALL

`-s` simulates the install and changes nothing. Check the output for anything unexpected under "REMOVED" or "DOWNGRADED".
```sh
sudo apt install -s \
  percona-server-common=$VERSION \
  percona-server-client=$VERSION \
  percona-server-server=$VERSION \
  percona-xtrabackup-84=$BACKUP_VERSION
```

STEP 7. INSTALL THE PACKAGES

One command is enough, because `apt` works out the correct order. Set the MySQL root password if prompted. If you leave it blank, log in with `sudo mysql`.
```sh
sudo apt install \
  percona-server-common=$VERSION \
  percona-server-client=$VERSION \
  percona-server-server=$VERSION \
  percona-xtrabackup-84=$BACKUP_VERSION
```

STEP 8. VERIFY VERSION OF EACH PACKAGE
```sh
dpkg -l | grep -i percona
mysqld --version
xtrabackup --version
```

STEP 9. LOCK THE VERSION

This stops `apt upgrade` from moving you to a newer version.
```sh
sudo apt-mark hold percona-server-common percona-server-client percona-server-server percona-xtrabackup-84
apt-mark showhold
```
Held packages do not get security updates. To allow upgrades again:
```sh
sudo apt-mark unhold percona-server-common percona-server-client percona-server-server percona-xtrabackup-84
```

STEP 10. ENABLE MYSQL SERVICE TO AUTO-START ON REBOOT
```sh
sudo systemctl enable mysql
```

STEP 11. START MYSQL SERVICE
```sh
sudo systemctl start mysql
```

STEP 12. CHECK STATUS OF MYSQL SERVICE
```sh
systemctl status mysql
```

### VERIFICATION
```sh
pidof mysqld
sudo ss -ntlp | grep 3306
sudo lsof -u mysql
sudo mysql -e "SELECT VERSION();"
```
If you set a root password, use `mysql -u root -p -e "SELECT VERSION();"` for the last command.

### TROUBLESHOOTING
| Message | Cause and fix |
|---|---|
| `Version '...' for '...' was not found` | The version does not exactly match step 4. Copy it again, including the ending. |
| `has no installation candidate` | The repo is not enabled, or has no build for your Ubuntu release. Repeat step 3. |
| `Packages were downgraded and -y was used without --allow-downgrades` | A newer version is already installed. Stop and back up your data before downgrading. |

### RED HAT TO UBUNTU REFERENCE
| Red Hat | Ubuntu |
|---|---|
| `yum install package-$VERSION.el7.x86_64` | `apt install package=$VERSION` |
| `yum --showduplicates list package` | `apt-cache madison package` |
| `rpm -qa \| grep -i percona-server` | `dpkg -l \| grep -i percona` |
| `percona-server-shared`, `percona-server-shared-compat` | Not needed. `apt` installs any required libraries. |
| `percona-xtrabackup-80` | `percona-xtrabackup-84` (must match the 8.4 server series) |
| `mysqld.service` | `mysql.service` |
