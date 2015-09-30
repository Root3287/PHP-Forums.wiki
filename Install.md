# **Install**

## Notes

This is under development and this will also change depending on the version you are on.

## Beta 0.1.\*

This installation is kinda simple.

1. Drag and drop the content of the PHP-Forums from the zip file into your home or what ever directory you are working on. Do not go to your browser yet it will give you an error!
2. While in your file manager go to inc/init.php and edit it with a Notepad(Window only), Notepad++(Windows only), TextEdit(Macs), or what ever you use to edit code files.
3. Find and edit the values of the $_GLOBALS['config'] array. Especially under mysql: user, password, db, port; the installation files will automatically use these values.
4. Access phpmyadmin/SQL GUI and make a new database with the name of the db value you put for the config.
5. Now you can access your web browser and goto where wherever you copy the files. Then access the install.php file. This will take some time to load. It will make the tables and other items.
6. Go to the home page and register. Be the first to register because it will make you admin.