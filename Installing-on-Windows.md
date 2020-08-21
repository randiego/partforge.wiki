
The following installation instructions are for Windows Server 2019 with the following WAMP stack:
* Apache 2.4
* PHP 7.3
* MariaDB 10


## Install Wampserver

Go to  https://www.wampserver.com/en/ and download and install the 64 bit installer.

We want to use MariaDB on the standard port (3306), so we first need to remove MySQL inside wampserver 
because it's using this port.  Right click the WAMP icon in the tool tray to access this menu.  Unselect "Allow MySQL"

![Disabling MySQL](images/windows-install-1.PNG)

Change the port for MariaDB to 3306:

![Changing Port for MariaDB](images/windows-install-2.PNG)

To to make sure Apache and MariaDB automatically run on server restart, you should set service to start automatically.  See https://stackoverflow.com/questions/13761340/have-wamp-start-automatically-upon-windows-start-up-without-logging-on-or-any-u

## Install the Source for PartForge

Download the zip file from the repository: https://github.com/randiego/partforge/archive/master.zip

Unzip this to c:\wamp64\www\partforge\ so it looks like this:

![folder structure for PartForge source](images/windows-install-0.PNG)

## Add an Alias for /partforge

From the WAMP pop-up menu, add an alias so that http://localhost/partforge/ points to the public folder in the PartForge source:

![Add an Alias](images/windows-install-3.PNG)
![Add an Alias](images/windows-install-4.PNG)

From the WAMP menu, edit the alias you just created and replace the lines inside the <Directory ...> </Directory> tag with the following lines:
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

## Create the Database and User using phpMyAdmin

Launch phpMyAdmin from the WAMP popup menu.  Log in with username "root" and blank password (the default for a new installation).

Select the Users tab and click Add user.  Next define the user and host and set a password.   Also select Create database with same name and grant all priveleges.

![Add User and Database](images/windows-install-6.PNG)

Finally click Add user.

## Run the PartForge Install Script

Run the install script here: http://localhost/partforge/install.php

The installer may warn about settings and missing php extensions.  For example:

![Server Environment](images/windows-install-8.PNG)

To fix settings use the WAMP popup to edit the php.ini file.  If there are extensions missing, you should be able to activate them from the WAMP menu item for PHP extensions.

On the next page of the installer you enter the parameters for the database and user you just created:

![Enter Database Parameters](images/windows-install-9.PNG)

You can choose to initialize PartForge with an empty database or a demo database.

Next you define email addresses that are used for various admin functions.

All these parameters can changed later by editing the /partforge/config.php file.

## Configure the Mailer

In order to receive change notification for parts and procedures and to handle user account requests, you need to identify an SMTP mail server.   To do this, edit /partforge/config.php and uncomment and define the parameters for phpmailer_host and phpmailer_port.  For the mailer host, enter the name (or IP address) of your SMTP server:

![Define SMTP Server Address](images/windows-install-11.PNG)

If needed, open port 25 on the server firewall.

## Define a Name on the Network (optional)

For access from other computers on the network, you should have your system administrator define a name (example, SERVERNAME)for the server on the network so that the partforge installation can be accessed as:
http://SERVERNAME/partforge.

If PartForge is the only application running on the server, you might find it convenient to automatically redirect any traffic that goes to the server root to the PartForge installation.  Do this by creating a file called index.php and placing it in the document root (c:\wamp64\www\).  The file contains the three lines:
```
<?php
header("Location: http://SERVERNAME/partforge");
exit;
```

## Setup Task Scheduler

For proper handling of automatic email notifications as well as other housekeeping activities, you need to setup a scheduled tasks in Windows to access this URL once a minute:
```
http://SERVERNAME/partforge/cron/servicetasks
``` 




