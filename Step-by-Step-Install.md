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

# Step 4: Google Developer's Console
[Google API Key Config](https://github.com/michaelpare/duplicityProject/wiki/Create-Google-API)

# Step 5: Configurations

### Create Config File

`nano /home/<username>/.duplicity/credentials`

![](https://i.imgur.com/LqNA6Yn.png)

Download this file here:

[File Link](https://github.com/michaelpare/duplicityProject/blob/master/credentials.txt)

### Set up GOOGLE_DRIVE_SETTINGS variable:

`export GOOGLE_DRIVE_SETTINGS=/home/<username>/.duplicity/credentials`

# Step 6: Test Duplicity

### Create Test Files:

`cd ~`

`mkdir test`

`touch test/file{1..100}`

### Run Duplicity

`duplicity ~/test gdocs://<google_account_name>@gmail.com/duplicity`

This will lead you to a verification link, which you should copy paste into a web browser. After allowing permissions, it will give you a code that you have to paste into the program. Duplicity should store a cache at `/home/<username>/.duplicity/gdrive.cache` so you don't have to do this again.

You will also notice that Duplicity will automatically create a GPG passphrase and encryption for the file. If it doesn't, simply create a key and use `--encrypt-key <gpg_public_key_id>` in the duplicity command to encrypt. 

If this is successful, the output will look like this:

![](https://i.imgur.com/TWzRjgg.png)

# Step 7: Creating the Hourly Backup Script and Implementing mysqldump

We will use cron to make an hourly task.

`nano /etc/cron.hourly/duplicity.full`

### duplicity.full:

![](https://i.imgur.com/WYWdq2y.png)

Download this file here:

[File Link](https://github.com/michaelpare/duplicityProject/blob/master/duplicity.full)

### Set Permissions:

`chmod 755 /etc/cron.hourly/duplicity.full`

# Step 9: Test and Verify Backup

Download the backup by using the command:

`duplicity gdocs://<google_account_name>@gmail.com/duplicity ~/test`
