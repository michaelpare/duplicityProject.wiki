# Step 1: Create a Google Drive

Use a google account and create a backup folder call duplicity.

![](https://i.imgur.com/zmdbWyw.png)

# Step 2: Set up Database Dumps

We will create dumps using mysqldump

### Make the group backup owner of /var/backups

`sudo chgrp backup /var/backups`

### Give backup group read and write permissions

`sudo chmod g+rw /var/backups`

### Create SQL folder in backups

`mkdir /var/backups/mysql`

### Add your own account to the backup group

`sudo usermod -aG backup <username>`

## Create a special SQL user account for performing backups

### Log into MySQL

`mysql -u root -p`

### Create a new database user account
 
`CREATE USER 'backup'@'localhost' IDENTIFIED BY '<db_password>'`

### Grant read-only privileges

`GRANT SELECT,EVENT,TRIGGER,SHOW DATABASES ON *.* TO 'backup'@'localhost';`

## Set up DB Backup Command:

This backup command zips all databases into a single file that is timestamped. 

`mysqldump -u backup -h localhost -p <backuppassowrd> --all-databases | gzip -9 > /var/backups/sql/all_$(date "+%Y.%m.%d-%H.%M.%S").sql.zip`

# Step 3: Install Duplicity + Dependencies

## Dependencies

Run the following, if python doesn't work then run all of those commands without 3s: 

`sudo apt-get install libpopt-dev libpopt0`

`sudo apt-get install libbz2-dev`

`sudo apt-get install pip3 pip python3 python3-setuptools python3-dev`

`pip install pydrive (this is the library that handles OAuth2 negotiation between Duplicity and Google Drive API)`


`cd ~`

`wget https://github.com/librsync/librsync/archive/v2.2.0.tar.gz`

`tar xzvf v2.2.0.tar.gz -C librsync`

`cd librsync`

`sudo cmake .`

`sudo make all check`

`sudo make && sudo make install`

## Duplicity

`cd ~`
`wget https://code.launchpad.net/duplicity/0.8-series/0.8.11/+download/duplicity-0.8.11.1596.tar.gz`

`tar xzvf duplicity*`

`cd duplicity*`

`sudo python setup.py install`

## Set up a definition for LD_LIBRARY_PATH

Duplicity needs this so it can find librsync shared library objects.

`sudo nano /etc/ld.so.conf.d/librsync.so.2.conf`

### Inside librsync.so.2.conf:

`/usr/local/lib`

Then run:

`sudo ldconfig`

# Google Developer's Console:
[Google API Key Config](https://github.com/michaelpare/duplicityProject/wiki/Create-Google-API)

# Configurations

### Create Config File

`nano /home/<username>/.duplicity/credentials`

![](https://i.imgur.com/LqNA6Yn.png)

