# Installing PartForge

PartForge requires a modern version of PHP, MariaDB/MySQL, and the Apache webserver.  This means it can be hosted on any modern desktop or server machine.  This chapter gives detailed step-by-step instructions for installing PartForge on both Windows and the Centos 8 Linux distribution.

## Security Considerations

Before installing PartForge, you should consider the security implications.  PartForge is intended for use inside a trusted network (an intranet). It has an API that is not password protected. It is protected only by virtue of having no web GUI and by the fact that the API is primarily meant for viewing existing data and adding Parts and Procedures, but not changing existing Parts and Procedures. If it does need to appear on an internet-facing server, you should disable the API using the `enable_open_api` parameter (see [System Configuration File](System-Administration-and-User-Management#system-configuration-file-configphp)).

## Installing PartForge on Windows

The following installation instructions are for Windows Server 2019 with the following WAMP stack:

* Apache 2.4
* PHP 7.3
* MariaDB 10


### Install Wampserver

Go to  https://www.wampserver.com/en/ and download and install the 64 bit installer.

We want to use MariaDB on the standard port (3306), so we first need to remove MySQL inside wampserver because it's using this port.  Right click the WAMP icon in the tool tray to access this menu.  Unselect "Allow MySQL"

![Unselect Allow MySql](images/windows-install-1.PNG)

Change the port for MariaDB to 3306:

![Changing Port for MariaDB](images/windows-install-2.PNG)

To to make sure Apache and MariaDB automatically run on server restart, you should set service to start automatically.  See https://stackoverflow.com/questions/13761340/have-wamp-start-automatically-upon-windows-start-up-without-logging-on-or-any-u

### Install the Source for PartForge

Download the zip file from the repository: https://github.com/randiego/partforge/archive/master.zip

Unzip this to c:\\wamp64\\www\partforge\\ so it looks like this:

![folder structure for PartForge source](images/windows-install-0.PNG)

### Add an Alias for /partforge

From the WAMP pop-up menu, add an alias so that http://localhost/partforge/ points to the public folder in the PartForge source:

![Add an Alias](images/windows-install-3.PNG)

![Add an Alias](images/windows-install-4.PNG)

From the WAMP menu, edit the alias you just created and replace the lines inside the `<Directory ...> </Directory>` tag with the following lines:
```
Options Indexes FollowSymLinks MultiViews
AllowOverride none
Order allow,deny
Allow from all
RewriteEngine on
RewriteCond %{SCRIPT_FILENAME} !-f
RewriteCond %{SCRIPT_FILENAME} !-d
RewriteCond %{REQUEST_URI} ^/partforge
RewriteRule ^(.*)$ /partforge/index.php/$1
```
Be sure to keep the original Alias line and Directory start and close tags.

### Create the Database and User using phpMyAdmin

Launch phpMyAdmin from the WAMP popup menu.  Log in with username "root" and blank password (the default for a new installation).

Select the Users tab and click Add user.  Next define the user and host and set a password.   Also select Create database with same name and grant all priveleges.

![Add User and Database](images/windows-install-6.PNG)

Finally click Add user.

### Run the PartForge Install Script

Run the install script here: http://localhost/partforge/install.php

The installer may warn about settings and missing php extensions.  For example:

![Server Environment](images/windows-install-8.PNG)

To fix settings use the WAMP popup to edit the php.ini file.  If there are extensions missing, you should be able to activate them from the WAMP menu item for PHP extensions.

On the next page of the installer you enter the parameters for the database and user you just created:

![Enter Database Parameters](images/windows-install-9.PNG)

You can choose to initialize PartForge with an empty database or a demo database.

Next you define email addresses that are used for various admin functions.

All these parameters can be changed later by editing the /partforge/config.php file.

### Configure the Mailer

In order to receive change notifications for parts and procedures and to handle user account requests, you need to identify an SMTP mail server.   To do this, edit `/partforge/config.php` (see [System Configuration File](System-Administration-and-User-Management#system-configuration-file-configphp)) and uncomment and define the parameters for `phpmailer_host` and `phpmailer_port`.  For the mailer host, enter the name (or IP address) of your SMTP server:

![Define SMTP Server Address](images/windows-install-11.PNG)

If needed, open port 25 on the server firewall.

### Define a Name on the Network (optional)

For access from other computers on the network, you should have your system administrator define a name (example, SERVERNAME) for the server on the network so that the PartForge installation can be accessed as: http://SERVERNAME/partforge.

If PartForge is the only application running on the server, you might find it convenient to automatically redirect any traffic from the server root to the PartForge installation.  Do this by creating a file called `index.php` and place it in the document root (`c:\wamp64\www\`).  The file contains the three lines:
```
<?php
header("Location: http://SERVERNAME/partforge");
exit;
```

### Setup Task Scheduler

For proper handling of automatic email notifications as well as other housekeeping activities, you need to setup a scheduled task in Windows to run the `cron/servicetasks` process.  You can use the `curl` command in the Actions tab in Windows Task Scheduler:
```
curl http://SERVERNAME/partforge/cron/servicetasks
```

The trigger should be set up to fire once a minute.  One way to do this is by selecting a Daily trigger in the appropriate dialog in the Task Scheduler, then under Advanced Setting: "Repeat task every 1 minute" for a duration of 1 day.  (Tip: If the selector only offers "5 minutes", you can type in a "1".)

## Installing PartForge on Centos 8

At the time of writing, this installation result in a CentOS 8 virtualbox image running PartForge with the following stack:

* Apache 2.4.37
* PHP 7.2.11
* MariaDB 10.3.17

### Download and run the VirtualBox CentOS image.

Go to https://www.linuxvmimages.com/ and download the VirtualBox image for the CentOS 8 Minimal Installation. Take note of the login details for the image (username = centos, password = centos).

If you don't already have the Oracle VM VirtualBox Manager, go to https://www.virtualbox.org/ and download and install it.

Extract the .ova file and import it using the VirtualBox Manager.

Start the image to boot the virtual machine.

### Log in to the VM

Once the VM is running, you can log in using the indicated username and password.  You can log in from the console that pops up, or note the displayed IP address on the welcome message on the console and then use a terminal program (On Windows: https://www.putty.org/) to SSH to the IP address of the VM. If you can't find the IP address (probably something like 192.168.n.n), log in to the console and run ```ifconfig```.

Once you are logged-in make sure you have the text editor nano and utility wget using ```sudo yum install nano wget```.

### Install Apache, MariaDB, and PHP

#### Install Apache



```
sudo yum install httpd
sudo systemctl enable httpd.service
sudo systemctl start httpd.service
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Open a web browser and navigate to the same IP address as above.  You should see the Apache server test page.

#### Relax the SELinux security settings

In order for these installation instructions to work, the Linux security settings need to be moderated. The second command opens the nano editor:

```
sudo setenforce 0
sudo nano /etc/selinux/config
```

Change the line to  ```SELINUX=permissive``` and save the file.

#### Install and configure MariaDB as follows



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

#### Install PHP



```
sudo yum install php php-mysqlnd
sudo systemctl restart httpd
```

### Install PartForge and Configure

#### Download PartForge source and put it on the server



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

#### Create the database

Open the MariaDB monitor and create the empty database (Use a different password for ```partforgepw``` if you like):

```
mysql -u root -p
CREATE USER 'partforgeuser'@'localhost' IDENTIFIED BY 'partforgepw';
CREATE DATABASE partforgedb;
GRANT ALL PRIVILEGES ON partforgedb.* TO 'partforgeuser'@'localhost';
FLUSH PRIVILEGES;
exit
```

#### Run the PartForge installer

Browse to ```http://{MYIP}/partforge/install.php``` and follow the steps to agree to the license and to perform checks and initialize the database and the configuration.  Here are some actions that might be needed to get all green on the Server Enviroment checks:

* Set date.timezone by editing the php.ini file as follows ```sudo nano /etc/php.ini``` and change the line for the date.timezone (see https://www.php.net/manual/en/timezones.php).  For example:

```
date.timezone = America/Los_Angeles
```

Save and exit.  Restart the server with ```sudo systemctl restart php-fpm``` and refresh the install.php page to see the error fixed.

* Fix memory_limit and post_max_size in the same way.

* Missing extensions like ```gd, json, mbstring``` can be install using yum like this:

```
sudo yum install php-gd php-json php-mbstring
```

#### Configure cron

Certain maintenance tasks need to be run on a regular basis to support notifications, new user workflow, and various database optimization tasks.  To enable this open the crontab editor

```
sudo EDITOR=nano crontab -e
```

Then add the following line and save:

```
* * * * * /usr/bin/wget -q -O ->> /var/www/partforge/partforge_cron.log "http://localhost/partforge/cron/servicetasks"
```

#### Log in

When you have completed the install.php script, you are then prompted to login at ```http://{MYIP}/partforge/``` with login id = admin, password = admin.



