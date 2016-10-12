# Welcome to the Bingo-Framework wiki!

Before you use the Bingo Framework, you should be in a position to install the software on your platform of preference.
Your server should have the following requirements:
* PHP >= 5.4
* MYSQL
* PDO PHP extension
* Composer

###Composer
Since Bingo handles Composer dependencies which are installed to the packages directory, the tool will come in quite handy. Installation of Composer is recommended.

###Public directory
After downloading the software, make the public folder your web root directory by typing the following text in your httpd.conf file:

```
<VirtualHost *:$PORT>
<Directory $DIRECTORY>
Options +FollowSymLinks 
Options All -Indexes
IndexIgnore *
</Directory>
ServerName localhost
ServerAlias localhost 127.0.0.1
ScriptAlias /cgi-bin/ C:/xampp/cgi-bin/
DocumentRoot $DIRECTORY/public
</VirtualHost>
```

###Configuration file
The primary configuration file found in the App folder has the options you will require to develop your application. Each option is described in elaborately typed doc-blocs.

###Landing page
Upon completing the download and installation processes, launch the landing page by typing the URL http://$HOST:$PORT in your browser's address bar. If you are using a local testing server, the $HOST will be localhost which is currently supported by the framework.

