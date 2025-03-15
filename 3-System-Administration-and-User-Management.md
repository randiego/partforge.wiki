# System Administration and User Management

## Server Administration

Details about the configuration of the server, including file locations and database connection information can be found in the documentation for [Installing PartForge](2-Installing-PartForge#installing-partforge). This section focuses instead on day-to-day server maintenance tasks.

### System Configuration File (config.php)

When PartForge is installed, the basic settings that are specific to your installation like the database settings, email settings, and file locations are all specified in the file `<installdir>/config.php`, where `<installdir>` is most likely `c:\wamp\www\partforge\` for Windows, or `/var/www/partforge/` for Centos.

The default values for all the available parameter are set in the file  `<installdir>/application/init.php`. But this file should never be modified. Instead, you should only use the `init.php` file to figure out  the names of the various settings that can be change. When PartForge is accessed, it always reads the settings in the `init.php` file first, and then reads the `config.php` file to override any values set in the `init.php` file. By changing only the `config.php` file you ensure that your customizations do not get deleted when you [upgrade PartForge](#upgrading-partforge) since `config.php` is never overwritten during an upgrade.

As an example of a change you might make, suppose you want to replace the PartForge logo with your own organization's logo. if you search through `init.php` you will find the parameter

```php
$config['logo_file'] = '/images/logo.png'; // graphic at top of all webpages.
```

Again, don't change this setting here. Instead, copy this line and paste it into the file `<installdir>/config.php` and edit the new line to point to your own graphic image.

Note that not all the parameters in `init.php` are meant to be overridden and some are experimental. So be careful.

### Posting Banner Messages

![image-20210726073402511](images/image-20210726073402511.png)

It is sometimes useful to post a banner message like this to notify active users of PartForge of pending maintenance or other news. An Administrator type user can post this message as follows:

1. Log in as an Administrative user
2. Click the Settings Tab.
3. Under the Banner section, enter a message.
4. Set the Show Time and Hide Time.
5. Click Save.

The message will then appear at the top of all user's pages for the time range specified.

### Email all PartForge Users

The easiest way to email all users is to

1. Log in and click on the Users tab.
2. Click the Get Email Addresses button.
3. Click the Send email link for the types of users you want to email. This opens pre-addressed composer window in your personal email client.

### Backing up PartForge

#### Important Data Locations

The PartForge application stores site-specific data in the following locations:

- **Documents Directory**: This is where all the uploaded files and images are stored. The default location is `<installdir>/documents/`, but the exact location is determined by the [Configuration Settings](#system-configuration-file-configphp) `document_path_base` and `document_directory`.
- **MySQL/MariaDB Database**: The PartForge database contains all the metadata and the complete structure of your PartForge installation. The connection details for your installation are also found your `config.php` file and were setup as part of the original [Installation Process](2-Installing-PartForge#installing-partforge). The exact location of the data on the file system will depend on the operating system and configuration. If you installed a WAMPServer in Windows, you might find it here: `C:\wamp64\bin\mysql\mysqlX.X.XX\data` for example. On Centos, a typical location would be here: `/var/lib/mysql`. You will know it's the right place if one the subdirectories has the same name as the PartForge database (for example, `partforgedb`) .
- **Configuration File**: The file `<installdir>/config.php` described above contains the unique configuration of your PartForge installation.

For disaster recovery, you only need to have a copy of these three items to rebuild your PartForge installation.

#### Backups

The Documents Directory and Configuration are straightforward to back up since they are normal file-system files.

The MySQL data requires a different approach since the backup of the database can be corrupt if there are any update operations that occur between when the backup is started and when it is finished. This is not a PartForge thing.  This is true of any SQL-type database.

One way to get a good backup from the database is to make sure any processes that can modify the database files are stopped during the backup process.

The backup sequence should ideally look like this:

1. Stop the Services. On Windows, you can stop the services by running commands similar to this in a Command window started with Administrator privileges:

   ```
   net stop wampapache64
   net stop wampmysqld64
   ```

   On Centos it will be something like this:

   ```
   sudo systemctl stop httpd.service
   sudo systemctl stop mariadb
   ```

2. Perform the backups of the entire server, or these three locations

   - Documents Directory
   - SQL Data Directory
   - Configuration File

3. Restart the services with the corresponding ```start``` commands instead of ```stop``` commands.

Restoring from such a backup requires the same three step process of stopping services, restoring files, and restarting services.

An added level of backup security can be had by using the ```mysqldump``` command. This command can be scheduled to run periodically to export the database to a ```.sql``` file that can then be included in your file system backups. Details for how to do this for your system can be found online. The command will be something like this:

```
mysqldump -f -upartforgeuser -ppartforgepw partforgedb --add-drop-table > mybackup.sql
```

This command is run with the database server still running and could be part of a continuously running hot backup arrangement. Note that you may need to grant more permissions to the user specified in this command for the operation to work.

The advantage of using ```msqydump``` for creating database snapshots is that the exported data is portable to a new installation of MySQL or MariaDB. So if you were migrating to a completely new installation of PartForge with possibly a different version of SQL, then you could import the database data from the ```.sql``` file.

## Upgrading PartForge

The following procedures will overwrite all the source files in your PartForge installation except for the config.php files and data directory. In these examples, the source that is fetched is the absolute latest version on the [Github repository](https://github.com/randiego/partforge). Be sure to logout of PartForge when you do this and stop the services (see [Backups](#backups)). If the update involves any changes to the database, a notice and a prompt to perform an automatic upgrade will appear when you return to the login page. You should immediately follow the prompts to complete the database update.

### Upgrading on a Windows Server Using PowerShell

1. Edit the [System Configuration File](#system-configuration-file-configphp) and uncomment (or add) the line setting `$config['lockout_all_users'] = true;`.

2. Create a new file called ```upgrade_partforge.ps1``` inside your PartForge installation directory. This is the directory with your config.php file. Copy the following PowerShell script into it:

   ```powershell
   #Requires -RunAsAdministrator
   $right_place = Test-Path -Path ".\application\controllers"
   if ($right_place) {
       $source = "https://github.com/randiego/partforge/archive/master.zip"
       Write-Output "Downloading $source"
       $tmpzip = New-TemporaryFile | Rename-Item -NewName { $_ -replace 'tmp$', 'zip' } –PassThru
       Invoke-WebRequest -OutFile $tmpzip $source
       $unzipped = New-TemporaryFile | %{ rm $_; mkdir $_ }
       Write-Output "Unzipping to $unzipped"
       $tmpzip | Expand-Archive -DestinationPath $unzipped -Force
       $tmpzip | Remove-Item
       $base = "$unzipped\partforge-master\partforge"
       Remove-Item $base"\sessions" -Recurse
       Remove-Item $base"\reports" -Recurse
       Remove-Item $base"\documents" -Recurse
       Remove-Item $base"\public\reports" -Recurse
       Remove-Item $base"\public\install.php" -Recurse
       $partforgeloc = pwd
       Write-Output "Copy to PartForge directory $partforgeloc"
       Copy-Item $base"\*" -Destination $partforgeloc -Recurse -Force
       $unzipped | Remove-Item -Recurse
       Write-Output "done."
   }
   else {
       Write-Output "This command is not located in a valid PartForge source location"
   }
   ```

3. Open a command window as administrator (windows key, start typing "command", then right click on the popup search result, Run as Administrator).

4. cd to your PartForge installation directory and issue the command:

   ```
   powershell -ExecutionPolicy ByPass -File upgrade_partforge.ps1
   ```

5. Edit the [System Configuration File](#system-configuration-file-configphp) and comment out `$config['lockout_all_users']` line to allow users back in again. Immediately attempt to log in, so that you can follow the upgrade prompt before any other users do. Not all upgrades will include the database, so you may not see this prompt.

![image-20211107072102507](images/image-20211107072102507.png)

### Upgrading on CentOS VirtualBox Installation

1. Edit the [System Configuration File](#system-configuration-file-configphp) and uncomment (or add) the line setting `$config['lockout_all_users'] = true;`.

2. Create a new file called ```upgrade_partforge.sh``` inside your PartForge installation directory. This is the directory with your config.php file. Copy the following bash script into it:

   ```bash
   #!/bin/sh

   CONTROLLERDIR="./application/controllers"

   if [ -d "$CONTROLLERDIR" ]; then
       source="https://github.com/randiego/partforge/zipball/master"
       tmpzip=$(mktemp)
       echo "Downloading from ${source} to ${tmpzip}"
       wget -O "${tmpzip}" "$source"
       unzipped=$(mktemp -d)
       echo "Extracting to ${unzipped}"
       unzip "$tmpzip" -d "$unzipped"
       base=$unzipped/randiego-*/partforge/
       rm -r $base/sessions
       rm -r $base/reports
       rm -r $base/documents
       rm -r $base/public/reports
       rm -r $base/public/install.php
       partforgeloc=$(pwd)
       echo "Copy to PartForge directory $partforgeloc"
       sudo cp -R $base/*  $partforgeloc
       sudo rm $unzipped -R
       sudo rm $tmpzip
       echo "Done."
   else
       echo "This script is not located in a valid PartForge source location."
   fi
   ```

3. cd to your PartForge directory and issue the shell command:

   ```
   /bin/sh upgrade_partforge.sh
   ```

4. Edit the [System Configuration File](#system-configuration-file-configphp) and comment out `$config['lockout_all_users']` line. Immediately attempt to log in, so that you can follow the upgrade prompt before any other users do. Not all upgrades will include the database, so you may not see this prompt.

![image-20211107071811982](images/image-20211107071811982.png)

## User Accounts

All users must log into PartForge to view and edit. So an important part of administering the system is dealing with account sign-ups, forgotten passwords, and making sure users have suitable permissions. This section describes how PartForge handles users.

### Account Types

The permissions structure for PartForge is simple with only 5 types of users, each with a fixed set of permissions and capabilities.

- *Guest* users can log in and view everything, including the User tab which lists all users of the system. This type of user cannot change anything, including their own account contact information. 
- *Technician* type users have the ability to view everything like the Guest user, but can also add and edit Parts and Procedures and associated comments. Most users will be this type.
- *Engineer/Author* type users have the capabilities of the Technician user, plus the ability to add, edit, and release [Part and Procedure Definitions](5-Guide-for-Engineers-Definition-Authors#the-definition-view-page).
- *Administrator* type users have the highest level of permissions, including the ability to create and edit accounts, perform advanced operations like deleting and editing data past it's editing grace period, and even the ability to masquerade as other users. These users also participate in the User management workflow. A good policy is to have 2 or 3 users of this type to cover account approvals.
- *Data Terminal* type users are for communal work stations or automated processes, individual users. This user type will be described in more detail [down below](#using-the-data-terminal-user-type).



### Registering Users, Recovering Login IDs and Passwords

The best practice is for every user to have their own account, no matter what the level of the user. To lessen the burden of account management, PartForge uses a self-registering workflow with an approval process spread among all the Administrator type users.

On the login page there is a "Register for new account" button and a "Forgot your Login ID or Password?" link on the main login page. This should be the starting point for Registering, or figuring out how to get in if you can't remember how.

If someone signs up for a new account, the system will send an email to one of the Administrator type users. The email will say what needs to be done (reset the password or confirm a new account). If the first recipient of the requests completes the workflow task (by clicking the link in the email) then none of the other admins will see the request. If the first admin doesn’t see it and respond within 10 minutes, the next admin will get an email request and so on. Preference for the order in which requests are sent to different admins is based on how active the admin user is in the system. So admin users that rarely login will only be notified as last resorts.

If you get a notice and one of the other Administrators gets to it before you do, then you will get a "Nevermind" email automaticaly as a courtesy.

The idea is to make these administration requests not very burdensome while keeping a reasonable level of responsiveness to the needs of the users.

*A warning about approving accounts*: People will try to sign up for duplicate accounts instead of recovering their existing credentials. Be sure to check for this when you approve a new account request. The system will help you by showing other accounts that have the same email address, but this is not bulletproof. In the end, if you determine this is a duplicate account request, you will need to delete the new account and inform the requester that they have an account and should try the "Forgot your Login ID or Password?" link.

By default, a new user account will be set to the type Guest. When you approve the account, you will need to set this to another type.  When in doubt, set it to the Technician type, as this is the lowest access type that can add and edit.

### Managing User Settings

Each user has a My Account tab that lets them manage their own name, email, and login information. Depending on the level of user, they should be encouraged to maintain these settings themselves. Other user setting are managed exclusively by an Administrator using the User Details page accessed from the Users tab:

![image-20210830223838199](images/image-20210830223838199.png)

#### Change User Type

Sometime users will need to have their user type upgraded. Most commonly this is upgrading from Technician to Engineer/Author so that they can modify definitions of parts. To do this, click the Edit button, select the appropriate User Type, and Save.

For this change to take effect, you may need to have the owner of the account log out and back in again.

#### Disabling Logins

You can't delete user accounts that have been active and created content. However you can disable logins. This is useful for accounts of people who have left the organization or who ended up with a duplicate account. You may need to disable logins for a user account while preserving all their data. This is done by simply changing the Login Enabled setting in the above form.

#### Login As

The Login As button on the User Details page lets you masquerade as another user. It effectively logs you in as them and gives you the same views they have. When you are masquerading, you will see this "Switch back to" button in the upper right:

![image-20210728081217843](images/image-20210728081217843.png)

Click this button to return to your own Administrator account. The Last Visit field and Login Count fields are not updated when you log in this way.

### Setup a Guest Account

It's can be helpful to setup a guest account for casual read-only users. To set this up, go to the Users tab and click the New User button and add the last name Guest, Login Id guest, and User Type Guest and then Save. The  next page lets you select a password. Choose "guest" for this too and say No to "Is this a temporary password?" and "Email the username?" then Save.

To let users know about the guest account, you should add a message to the login page. To do this, you need to [edit the System Configuration](#system-configuration-file-configphp) `config.php` to include (or uncomment) this line:

```php
$config['login_html_message'] = '<p>To browse with read-only access, use login=guest, password=guest</p>';
```

You will then see the message on the Login page:

![image-20210729071805146](images/image-20210729071805146.png)

### Using The Data Terminal User Type

Sometimes it is useful to have a dedicated Login ID tied to a specific device or test program. This can be useful as a replacement for a logbook on an actively used piece of test equipment. You might have an iPad or other tablet at a location that you want to quickly collect a few items of information without a burdensome login process.

1. Create a new user in PartForge of the type Data Terminal. Give it an appropriate name, and login id, like chargingstation. Choose a simple password that is easy to type on a tablet keypad.

2. Click on the Objects button to open a selector that lets you select only those part and procedure types that this user will be able to view and edit.

   ![image-20210729083143721](images/image-20210729083143721.png)

3. Select the object this user/test station will have access to:

   ![image-20210729083626366](images/image-20210729083626366.png)

   This narrowing of scope make it much quicker to enter and navigate just the data specific to this user.

4. Physically locate the tablet (if that's what you're using) at the workstation, connect to your network and browse to your PartForge server and log in as the terminal user (chargingstation in this case). When you login, you see a simplified view of the Procedures tab with only a button for the procedure(s) you select above:

   ![image-20210729084037047](images/image-20210729084037047.png)

5. If you click on Add New Battery Charge button, the input dialog will include a dropdown to select your own username in addition to any other fields defined for this procedure. This lets you identify yourself without a full formal login.
