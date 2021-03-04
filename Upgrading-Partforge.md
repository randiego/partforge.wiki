# Upgrading PartForge

The following procedures will overwrite all the source files in your PartForge installation except for the config.php files.  The source is the absolute latest version.  Be sure to logout of PartForge when you do this.  If the update involves any changes to the database, a notice and a prompt to perform an automatic upgrade will appear when you return to the login page.

## Upgrading on CentOS VirtualBox Installation

1. Create a new file called ```upgrade_partforge.sh``` inside your PartForge installation directory.  This is the directory with your config.php file.  Copy the following bash script into it:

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

2. cd to your PartForge directory and issue the shell command:

   ```
   /bin/sh upgrade_partforge.sh
   ```

## Upgrading on a Windows Server Using PowerShell

1. Create a new file called ```upgrade_partforge.ps1``` inside your PartForge installation directory.  This is the directory with your config.php file.  Copy the following PowerShell script into it:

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

2. Open a command window as administrator (windows key, start typing "command", then right click on the popup search result, Run as Administrator).

3. cd to your PartForge installation directory and issue the command:

   ```
   powershell -ExecutionPolicy ByPass -File upgrade_partforge.ps1
   ```
