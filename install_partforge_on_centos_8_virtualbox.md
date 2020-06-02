# Installing PartForge on a CentOS 8 VirtualBox on Windows

These instructions were vetted on a Windows 10 machine.

### 1. Download and run the VirtualBox CentOS image.

* Go to https://www.linuxvmimages.com/ and download the VirtualBox image for the CentOS 8 Minimal Installation.   
* If you don't already have the Oracle VM VirtualBox Manager, go to https://www.virtualbox.org/ and download it and install.  Take note of the login details for the image (username = centos, password = centos).
* Extract the .ova file and import it using the VirtualBox Manager.
* Start the image to bootup the virtual machine.  You may be asked to select your network adaptor.

### 2. Once the VM is running, you can log in using the indicated username and password.  

You can log in from the console that pops up, or note the displayed ip address on the welcome message on the console and then use a terminal program like PuTTY (https://www.putty.org/) to SSH to the IP address of the VM.

## 3. Install Apache, MariaDB, and php

Install Apache as follows:
```
sudo yum install httpd
sudo systemctl enable httpd.service
sudo systemctl start httpd.service
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```
Open a web browser and navigate to the same IP address as above.  You should see the Apache server test page.

Install MariaDB as follows:

```
sudo yum install mariadb-server
sudo systemctl start mariadb
sudo systemctl enable --now mariadb
sudo mysql_secure_installation
```
The last command will walk you through a wizard to secure the installation of MariaDB.  Set a root password (e.g., "admin") and follow other recommendations.

Now we need to make sure mariadb is configured properly for PartForge.  Use the command mode as follows to view the sql_mode parameter:

```
mysql -u root -p
select @@sql_mode;
exit
```
Make sure you do NOT see the value ONLY_FULL_GROUP_BY.  If this value is present, you will need to edit the /etc/my.cnf to add a new mode string to the [mysqld] section then "sudo systemctl restart mysqld" to restart.  Do not proceed until the select statement gives you the sql_mode without the ONLY_FULL_GROUP_BY option.


Now we add the database and user we need for PartForge. Replace MYPARTFORGEDBPASSWORD with a real password:

```
mysql -u root -p
CREATE USER 'partforgeuser'@'localhost' IDENTIFIED BY 'MYPARTFORGEDBPASSWORD';
CREATE DATABASE partforgedb;
GRANT ALL PRIVILEGES ON partforgedb.* TO 'partforgeuser'@'localhost';
FLUSH PRIVILEGES;
exit
```
Install PHP (7.2 in this case):

```
sudo yum install php php-mysqlnd
sudo systemctl restart httpd
```
## Install PartForge and Configure

You will need a text editor for some of the following.  To install nano:
```
sudo yum install nano
```
##### 1. Download ZIP from https://github.com/randiego/partforge/zipball/master and put it on the server.

You can unpack the PartForge file structure on a PC and upload it to your server, or if you are logged into your server with shell access:

```
wget https://github.com/randiego/partforge/zipball/master
unzip master
cd randiego-partforge-xxxxxxx    (or whatever its called)
mv partforge /var/www
```

We save it to ```/var/www``` so that the public directory is: ```/var/www/partforge/public```.  

##### 2. Create an Apache alias called partforge that points to the /public directory in the install package.

In Centos/Redhat, this can normally be done by adding the file partforge.conf (content as follows) to the ```/etc/httpd/conf.d/``` directory.

```
Alias /partforge/ "/var/www/partforge/public/" 
<Directory "/var/www/partforge/public/">
    Options Indexes FollowSymLinks MultiViews
    AllowOverride all
    Order allow,deny
    Allow from all
</Directory>
```

You may need to restart the webserver.

##### 3. Edit the /var/www/partforge/public/.htaccess file uncomment the correct section.

For use with aliases in this installation example, your .htaccess file should look like this:

```
RewriteEngine on
RewriteCond %{SCRIPT_FILENAME} !-f
RewriteCond %{SCRIPT_FILENAME} !-d
RewriteCond %{REQUEST_URI} ^/partforge
RewriteRule ^.*$ /partforge/index.php
```

##### 4. Create the database.

You can open phpMyAdmin or some other MySql management program and create a new database (select utf8_general_ci for collation) called, say, partforgedb and add a read/write access user and password (partforgeuser, partforgepw) with local access and grant all permissions on the database partfforgedb.

Or, if you have shell access, do the following:

```
mysql -u root -p
>CREATE USER 'partforgeuser'@'localhost' IDENTIFIED BY 'partforgepw';
>CREATE DATABASE partforgedb;
>GRANT ALL PRIVILEGES ON partforgedb.* TO 'partforgeuser'@'localhost';
``` 

##### 5. Browse to ```http://[host]/partforge/install.php``` and follow the steps to agree to the license and to perform checks and initialize the database and the configuration.
Note that if you get a 403 Forbidden message instead of the installer page, you may need to disable SELinux if you have that.  

##### 6. When you have completed the install.php script, you are then prompted to login at ```http://[host]/partforge/``` with login id = admin, password = admin.



