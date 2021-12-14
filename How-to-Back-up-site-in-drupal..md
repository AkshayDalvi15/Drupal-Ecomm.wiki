**Backup your Drupal files**
* Using your FTP client, download all your existing Drupal files to your hard drive and put the files in a folder called 'backup'.

**Backup your database with phpMyAdmin**

* Log in to PHPMyAdmin.
* Select your database from the dropdown box on the left.
* If you are upgrading a test site, choose your test site database. (to find the database name goto drupal_folder/sites/default/settings.php, search for database.)
* Click the "Export" tab
* Click "select all"
* Make sure to check the "structure" and "data" checkboxes
* Check "Save as File" desktop
* Click the "Go" button and save the .sql file to your desktop. Let's put it in the same 'backup' folder where you backed up your Drupal files.

**Backup of database using lando:**

 Export to a file named `DATABASE.TIMESTAMP.gz`

>    **lando db-export**

 Export to a file called dump.sql.gz

>    **lando db-export dump.sql**

 Export from a secondary database

>    **lando db-export --host db2** 

 Dump the result to stdout

>    **lando db-export --stdout**

 Dump to an absolute path
 NOTE: this is an absolute path in the target container, not on you host

>    **lando db-export /db/dump.zip**

**Importing Database file using Lando:**

 Import a file into the recipe-provided db

>    **lando db-import dump.sql**

 Import a file into an auxiliary second database called 'db2'
 with a db called `dataz`

>    **lando db-import dump.zip --host db2**

 Import without destroying the target database

>    **lando db-import dump.zip --no-wipe**

 Import using an absolute path
 NOTE: this is an absolute path in the target container, not on you host

>    **lando db-import /db/dump.zip**

 Import from a subdirectory

   > **lando db-import subdir/test.sql**

 Pipe stdout into db-import
 NOTE: this is a bit finicky right now

   > **cat dump.sql | lando db-import**

**Database backup using the Drush Command**

> drush sql-dump > filename.sql.

**Database restore using the Drush command**

> drush sql:cli < backup.sql  or  $(drush sql-connect) < backup.sql