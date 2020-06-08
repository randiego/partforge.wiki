To upgrade an installation with the latest PartForge source master, do the following:

```
wget -O master https://github.com/randiego/partforge/zipball/master
unzip master
cd randiego-partforge-xxxxxxx  (what you just unzipped)

rm -r partforge/sessions
rm -r partforge/reports
rm -r partforge/public/documents
rm -r partforge/public/reports
rm partforge/public/.htaccess
sudo cp -R partforge/*  /var/www/partforge/
```

This should overwrite all the source files except for the config.php files.  Be sure to logout of PartForge when you do this.  If the update involves any changes to the database, a notice and a prompt to perform an automatic upgrade will appear when you return to the login page.