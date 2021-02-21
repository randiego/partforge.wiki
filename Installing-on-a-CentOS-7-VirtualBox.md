
At the time of writing, this installation result in a CentOS 7 virtualbox image running PartForge with the following stack:
* Apache 2.4.6
* PHP 5.4.16
* MariaDB 5.5.65

## Download and run the VirtualBox CentOS image.

Go to https://www.linuxvmimages.com/ and download the VirtualBox image for the CentOS 7 Minimal Installation. Take note of the login details for the image (username = centos, password = centos).  

If you don't already have the Oracle VM VirtualBox Manager, go to https://www.virtualbox.org/ and download it and install.  

Extract the .ova file and Import Appliance using the VirtualBox Manager.

Start the image to bootup the virtual machine.

## Log in to the VM

Once the VM is running, you can log in using the indicated username and password.  You can log in from the console that pops up, or note the displayed ip address on the welcome message on the console and then use a terminal program (On windows: https://www.putty.org/) to SSH to the IP address of the VM. If you can't find the IP address (probably something like 192.168.n.n, log in to the console and run ```hostname -I```.

Once you are logged make sure you have the text editor nano and utilities wget and unzip using ```sudo yum install nano wget unzip```.

## Install Apache, MariaDB, and PHP

### Install Apache as follows:
```
sudo yum install httpd
sudo systemctl enable httpd.service
sudo systemctl start httpd.service
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```
Open a web browser and navigate to the same IP address as above.  You should see the Apache server test page.

### Relax the SELinux security settings

In order for these installation instructions to work, the Linux security settings need to be moderated. The second command opens the nano editor:
```
sudo setenforce 0
sudo nano /etc/selinux/config
```
Change the line to  ```SELINUX=permissive``` and save the file out.

### Install and configure MariaDB as follows:

```
sudo yum install mariadb-server
sudo systemctl start mariadb
sudo systemctl enable --now mariadb
sudo mysql_secure_installation
```
The last command will walk you through a wizard to secure the installation of MariaDB.  Set a root password (e.g., "admin") and follow other recommendations.

Now we need to make sure mariadb is configured properly for PartForge.  Use the command line as follows to view the sql_mode parameter:

```
mysql -u root -p
select @@sql_mode;
exit
```
Make sure you do NOT see the value ONLY_FULL_GROUP_BY or NO_ZERO_DATE or NO_ZERO_IN_DATE in the displayed value for ```sql_mode```.  If these values are present, you will need to edit the ```/etc/my.cnf``` to add a new mode string to the [mysqld] section then "sudo systemctl restart mysqld" to restart.  Do not proceed until the select statement gives you the sql_mode without the ONLY_FULL_GROUP_BY or NO_ZERO_DATE or NO_ZERO_IN_DATE options.

### Install PHP

```
sudo yum install php php-mysqlnd
sudo systemctl restart httpd
```
## Install PartForge and Configure

### Download PartForge source and put it on the server

```
wget -O master https://github.com/randiego/partforge/zipball/master
unzip master
cd randiego-partforge-xxxxxxx    (or whatever its called)
sudo mv partforge /var/www
```
This moves the source to ```/var/www``` so that the public directory is: ```/var/www/partforge/public```.  Copy the PartForge config file into place, and set file and folder permissions as follows:
```
cp /var/www/partforge/config-sample.php /var/www/partforge/config.php
chmod 666 /var/www/partforge/config.php
chmod 777 /var/www/partforge/documents
chmod 755 /var/www/partforge/public
chmod 777 /var/www/partforge/sessions
```
Install the Apache config file that will create a /partforge alias to the public directory:
```
sudo mv partforge.conf /etc/httpd/conf.d
sudo chown root:root /etc/httpd/conf.d/partforge.conf
sudo systemctl restart httpd.service
```
### Create the database

Open the MariaDB monitor and create the empty database (Use a different password for ```partforgepw``` if you like):

```
mysql -u root -p
CREATE USER 'partforgeuser'@'localhost' IDENTIFIED BY 'partforgepw';
CREATE DATABASE partforgedb;
GRANT ALL PRIVILEGES ON partforgedb.* TO 'partforgeuser'@'localhost';
FLUSH PRIVILEGES;
exit
```

### Run the PartForge installer

Browse to ```http://{MYIP}/partforge/install.php``` and follow the steps to agree to the license and to perform checks and initialize the database and the configuration.  Here are some actions that might be needed to get all green on the Server Enviroment checks:

* Set date.timezone by editing the php.ini file as follows ```sudo nano /etc/php.ini``` and change the line for the date.timezone (see https://www.php.net/manual/en/timezones.php).  For example:
```
date.timezone = America/Los_Angeles
```
Save and exit.  Restart the server with ```sudo systemctl restart httpd``` and refresh the install.php page to see the error fixed.

* Fix memory_limit and post_max_size in the same way.

* Missing extensions like ```gd, json, mbstring``` can be install using yum like this:
```
sudo yum install php-gd php-json php-mbstring
```

### Configure cron

Certain maintenance tasks need to be run on a regular basis to support notifications, new user workflow, and various database optimization tasks.  To enable this open the crontab editor
```
sudo EDITOR=nano crontab -e
```
Then add the following line and save:
```
* * * * * /usr/bin/wget -q -O ->> /var/www/partforge/partforge_cron.log "http://localhost/partforge/cron/servicetasks"
```

### Log in

When you have completed the install.php script, you are then prompted to login at ```http://{MYIP}/partforge/``` with login id = admin, password = admin.



