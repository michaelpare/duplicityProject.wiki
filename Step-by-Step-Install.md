# Step 1: Create a Google Drive

Use a google account and create a backup folder call duplicity.

![](https://i.imgur.com/zmdbWyw.png)

# Step 2: Set up Database Dumps

We will create dumps using mysqldump

### Make the group backup owner of /var/backups

`sudo chgrp backup /var/backups`

### Give backup group read and write permissions

`sudo chmod g+rw /var/backups`

### Add your own account to the backup group

`sudo usermod -aG backup <username>`

## Create a special SQL user account for performing backups

### Log into MySQL

`mysql -u root -p`

### Create a new database user account
 
`CREATE USER 'backup'@'localhost' IDENTIFIED BY '<db_password>'`

