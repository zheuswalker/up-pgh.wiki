# Server Installation Manual
## Project-Lifeline

### Install Apache2

* sudo apt-get update
* sudo apt-get install apache2

### Enable Apache2 modes

* sudo a2enmod headers proxy_http xml2enc proxy ssl proxy_wstunnel rewrite

### Enable rewrite mode
* sudo nano /etc/apache2/apache2.conf

***

* ``<Directory /var/www/>``
* ``Options Indexes FollowSymLinks``
* ``AllowOverride All ← this will be none and should be All``
* ``Require all granted``
* ``</Directory>``

***

### Install PHP 7.2

* sudo add-apt-repository ppa:ondrej/php
* sudo apt-get update
* sudo apt-get install php7.2
* sudo apt-cache search php7.2-*
* sudo apt-get install php7.2-fpm
* sudo apt-get install php7.2-mbstring php7.2-curl php7.2-json php7.2-xml php7.2-mysql php7.2-zip
* sudo apt-get install php-pear php7.2-dev
* sudo a2enmod proxy_fcgi setenvif
* sudo a2enconf php7.2-fpm
* sudo apt-get install libapache2-mod-php7.2
* pear config-set php_ini /etc/php/7.2/apache2/php.ini
* pecl config-set php_ini /etc/php/7.2/apache2/php.ini


### Restart Apache
* systemctl restart apache2

### Install MySQL phpMyAdmin

* sudo apt-get install mysql-server mysql-client
* sudo apt-get install phpmyadmin

### Create Mysql User
* sudo -i
* mysql
* CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
* GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
* FLUSH PRIVILEGES;

### VCS

* cd to /var/www/html/
* sudo apt-get install git
* git init
* git remote add origin https://github.com/zheuswalker/up-pgh
* git pull origin master

### Folder Configs

* cd to /var/www/
* chmod -R 775 /html
* chmod -R 775 /html/storage/logs
* chmod -R 775 /html/bootstrap
* cd /var/www/html

### Project Config Variables

* composer update
* Edit environment variables
* nano .env
* edit mysql credentials

### Import Mysql

* go to http://206.189.87.169/phpmyadmin/
* login as clay:zheuswalker17
* export up-pgh table (check the output file after, check if all procedures are exported too)
* import to prod-server

### Making pusher a service

* navigate to /var/www/html
* sudo apt-get install python
* python pusher_install.py