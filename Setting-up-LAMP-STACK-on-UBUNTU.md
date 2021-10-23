# STEPS FOR INSTALLING LINUX, APACHE, MYSQL, and PHP on ubuntu

## Installing APACHE  
1. sudo apt update
2. sudo apt install apache2
3. sudo ufw allow in "Apache Full"   ---> allowing incoming traffic on Apache Full profile.
4. sudo a2enmod rewrite  ----> enable clean urls by enabling apache rewrite.
_To check if the apache is successfully installed or not, run **http://localhost/**_

