## Upgrading on CentOS VirtualBox Installation

To upgrade an installation with the latest PartForge source master, do the following:

```
wget -O master https://github.com/randiego/partforge/zipball/master
unzip master
cd randiego-partforge-xxxxxxx  (what you just unzipped)

rm -r partforge/sessions
rm -r partforge/reports
rm -r partforge/documents
rm -r partforge/public/reports
rm -r partforge/public/install.php
sudo cp -R partforge/*  /var/www/partforge/
```

This should overwrite all the source files except for the config.php files.  Be sure to logout of PartForge when you do this.  If the update involves any changes to the database, a notice and a prompt to perform an automatic upgrade will appear when you return to the login page.

## Upgrading on a Windows Server Using PowerShell

1. Create a new file called ```upgrade_partforge.ps1``` inside your PartForge installation directory.  This is the directory with your config.php file.  Copy the following PowerShell script into it:

   ```powershell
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
       Copy-Item $base"\*" -Destination $partforgeloc -Recurse -force
       $unzipped | Remove-Item -Recurse
       Write-Output "done."
   } 
   else {
       Write-Output "This command is not located in a valid PartForge source location"
   }
   ```

2. Then create the file ```upgrade_partforge.bat``` in the same location with the contents:

   ```
   powershell -ExecutionPolicy ByPass -File upgrade_partforge.ps1
   pause
   ```

3. Run this batch file.

