# Create a Lukida Server on Linux (Ubuntu 16.04 LTS) Server using php7.
This document lists the steps to install Lukida on "Ubuntu 16.04 LTS Server". Additionally the pecl solr driver package will be configured, compiled and installed.

## Assumptions
* User for Lukida is created and called lukida
* User for Apache is called www-data

## Installation
Install Tools
  
    sudo apt-get –y install nano mc

Install Apache
  
    sudo apt-get -y install apache2

Check Apache
  
    service apache2 status

Check Apache using the ip-adress of ifconfig in your browser
  
    http://192.168.2.100/
 (Remember this url for later tests)

Install MySQL (Enter Password and remember it)
  
    sudo apt-get -y install mysql-server 

Secure MySQL
  
    mysql_secure_installation
 Answer the questions based on your security guidelines
 
Check MySQL
  
    service mysql status
 
Install PHP and related Apache-modules
  
    sudo apt-get -y install php libapache2-mod-php7.0
 
Create a testfile 
  
    sudo nano /var/www/html/info.php
Enter this text
  
    <?php
      Phpinfo();
    ?>
 
Enable fileaccess for webserver
  
    sudo chown lukida:www-data /var/www/html/info.php
 
Restart Webserver
  
    sudo service apache2 restart
 
Browser Test (You should see a PHP Info Screen containing installed modules)
  
    http://192.168.2.100//info.php
 
Install more Modules
  
    sudo apt-get -y install php7.0-mysql php7.0-curl php7.0-gd php7.0-intl php-pear php-imagick php7.0-imap php7.0-mcrypt php-memcache  php7.0-pspell php7.0-recode php7.0-sqlite3 php7.0-tidy php7.0-xmlrpc php7.0-xsl php7.0-mbstring php-gettext php-dev libcurl4-gnutls-dev xml2 libxml2-dev php-apcu openssh-server php-ssh2
 
Enable Apache Module
  
    sudo a2enmod ssl
    sudo a2enmod rewrite
    sudo a2ensite default-ssl
 
Restart Webserver
  
    sudo service apache2 restart
 
Browser Test (You should see a PHP Info Screen containing more installed modules)
  
    http://192.168.2.100//info.php
 
Install PhpMyAdmin (Choose apache2, Answer with Yes and enter and remember your password)
  
    sudo apt-get -y install phpmyadmin    
 
Browser Test
  
    http://192.168.2.100/phpmyadmin

Login to phpMyAdmin and create a new new user „lukida“ with a password and with hostname localhost and check "Create a database for that user and grant specific global privileges"
 
Download and Compile the Solr PECL Extension (Will take some time)
  
    sudo pecl install solr   (No, Enter, Enter)
 
Add the Extension to the system
  
    sudo nano /etc/php/7.0/apache2/php.ini

 (Find the Extention section and add these lines)
    ; Solr Extension
    extension=solr.so
 
Install PEAR Klasse File_MARC
  
    sudo pear install File_MARC

Restart Apache
  
    sudo service apache2 restart 

Browser Test (You should see a PHP Info Screen containing a new solr module)
  
    http://192.168.2.100//info.php

Import database

    cd /var/www/html/lukida
    mysql -hlocalhost -ulukida -p<Password> lukida

In the mysql shell enter
  
    source mysql_import.sql
 and leave the shell with 
  
    exit

Copy Lukida to /var/www/html 
  
 The result should be:
  
     /var/www/html/lukida/libraries/...
                         /kernel/...
 
Enable fileaccess for webserver
  
    cd /var/www/html
    sudo chown –R lukida:www-data lukida
    cd /var/www/html/lukida/libraries
    sudo chmod o+w luikida_jena
 
User Lukida into group www-data 
  
    sudo usermod -a -G www-data lukida
 
Create Virtual Host
  
    sudo nano /etc/apache2/sites-available/lukida.conf

Enter this virtual host and adapt it to your needs by replacing the bracket values
  
    <VirtualHost *:80>
        ServerName <Yourdomain>
        DocumentRoot /var/www/html/lukida/libraries/<lukida_xxx>
        SetEnv LIBRARY "<xxx>"
        SetEnv MODE "development"
        <Directory /var/www/html/lukida/libraries/<lukida_xxx>>
            DirectoryIndex index.php
            AllowOverride All
            Order allow,deny
            Allow from all
        </Directory>
    </VirtualHost>

Activate it
  
    cd /etc/apache2/sites-enabled
    ln –s ../sites-available/lukida.conf
 
Restart Webserver
  
    sudo service apache2 restart
 
Done