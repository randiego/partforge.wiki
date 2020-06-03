# Installing PartForge on a CentOS 8 VirtualBox on Windows

These instructions were vetted on a Windows 10 machine.

## Download and run the VirtualBox CentOS image.

Go to https://www.linuxvmimages.com/ and download the VirtualBox image for the CentOS 8 Minimal Installation. Take note of the login details for the image (username = centos, password = centos).  

If you don't already have the Oracle VM VirtualBox Manager, go to https://www.virtualbox.org/ and download it and install.  

Extract the .ova file and import it using the VirtualBox Manager.

Start the image to bootup the virtual machine.  You may be asked to select your network adaptor the first time.

## Once the VM is running, you can log in using the indicated username and password.  

You can log in from the console that pops up, or note the displayed ip address on the welcome message on the console and then use a terminal program (On windows: https://www.putty.org/) to SSH to the IP address of the VM.

Once you are logged make sure you have the following tools by installing them like so...
```
sudo yum install nano
sudo yum install wget
```
## Install Apache, MariaDB, and php

### Install Apache as follows:
```
sudo yum install httpd
sudo systemctl enable httpd.service
sudo systemctl start httpd.service
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```
Open a web browser and navigate to the same IP address as above.  You should see the Apache server test page.

### Relax the SELinux security settings as follows.  The nano command opens an editor:
```
sudo setenforce 0
sudo nano /etc/selinux/config
```
Change the line to  ```SELINUX=permissive``` and write the file out.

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
Make sure you do NOT see the value ONLY_FULL_GROUP_BY.  If this value is present, you will need to edit the /etc/my.cnf to add a new mode string to the [mysqld] section then "sudo systemctl restart mysqld" to restart.  Do not proceed until the select statement gives you the sql_mode without the ONLY_FULL_GROUP_BY option.

### Install PHP (7.2 in this case):

```
sudo yum install php php-mysqlnd
sudo systemctl restart httpd
```
## Install PartForge and Configure

### Download PartForge source and put it on the server.

Load the source onto the server. 

```
wget https://github.com/randiego/partforge/zipball/master
unzip master
cd randiego-partforge-xxxxxxx    (or whatever its called)
sudo mv partforge /var/www
```
This saves it to ```/var/www``` so that the public directory is: ```/var/www/partforge/public```.  Copy the config file into place, as well as the Apache config, and set file and folder permissions as follows:
```
cp /var/www/partforge/config-sample.php /var/www/partforge/config.php
chmod 666 /var/www/partforge/config.php
chmod 777 /var/www/partforge/public/documents
chmod 644 /var/www/partforge/public/.htaccess
chmod 755 /var/www/partforge/public
chmod 777 /var/www/partforge/sessions
```
Install the Apache config file that will create a /partforge alias to the public directory:
```
sudo mv partforge.conf /etc/httpd/conf.d
sudo chown root:root /etc/httpd/conf.d/partforge.conf
sudo systemctl restart httpd.service
```
##### 4. Create the database.

Now we add the database and user we need for PartForge. Replace ```partforgepw``` with a real password:

```
mysql -u root -p
CREATE USER 'partforgeuser'@'localhost' IDENTIFIED BY 'partforgepw';
CREATE DATABASE partforgedb;
GRANT ALL PRIVILEGES ON partforgedb.* TO 'partforgeuser'@'localhost';
FLUSH PRIVILEGES;
exit
```

##### 5. Browse to ```http://[host]/partforge/install.php``` and follow the steps to agree to the license and to perform checks and initialize the database and the configuration.  Here are some actions that might be needed:

* Set date.timezone by editing the php.ini file as follows ```sudo nano /etc/php.ini``` and change the set the line for the date.timezone (see https://www.php.net/manual/en/timezones.php).  For example:
```
date.timezone = America/Los_Angeles
```
Save and exit.
Restart server with ```sudo systemctl restart php-fpm``` and refresh the install.php page to see the error fixed.

* Fix memory_limit and post_max_size in the same way.

* Missing extensions like ```gd, json, mbstring``` can be install using yum like this:
```
sudo yum install php-gd php-json php-mbstring
```

##### configure cron

Certain maintenance tasks need to be run on a regular basis.  To enable this open the crontab editor
```
EDITOR=nano crontab -e
```
Then add the following line and save:
```
* * * * * /usr/bin/wget -q "http://localhost/partforge/cron/servicetasks"
```

##### 6. When you have completed the install.php script, you are then prompted to login at ```http://[host]/partforge/``` with login id = admin, password = admin.



