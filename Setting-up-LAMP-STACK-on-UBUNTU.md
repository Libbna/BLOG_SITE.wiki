# STEPS FOR INSTALLING LINUX, APACHE, MYSQL, and PHP on ubuntu

## Installing APACHE  
1. sudo apt update
2. sudo apt install apache2
3. sudo a2enmod rewrite  ----> enable clean urls by enabling apache rewrite.

_To check if the apache is successfully installed or2 not, run **http://localhost/**_

## Installing MYSQL
1. sudo apt install mysql-server
2. sudo mysql  ---> This will connect to the MySQL server as the administrative database user root,
3. To exit the MySQL console, type: exit

## Installing PHP
1. sudo apt install php libapache2-mod-php php-mysql
2. php -v ---> to check whether the php is installed or not. 
