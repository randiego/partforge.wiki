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

