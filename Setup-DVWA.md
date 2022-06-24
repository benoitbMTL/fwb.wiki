`sudo apt update -y`

`sudo apt upgrade -y`

`sudo apt autoremove -y`

`sudo apt-get -y install openssh-server`

`sudo apt-get -y install dos2unix`

`sudo apt install -y git-all`

`sudo apt install vim-tiny -y`

`sudo apt-get -y install apache2 mariadb-server php php-mysqli php-gd libapache2-mod-php`

`cd /var/www/html`



`sudo git clone https://github.com/digininja/DVWA.git dvwa`
`sudo wget https://raw.githubusercontent.com/benoitbMTL/fwb/main/index.php`
`sudo wget https://raw.githubusercontent.com/benoitbMTL/fwb/main/badsite.html`
`sudo wget https://raw.githubusercontent.com/benoitbMTL/fwb/main/wso.php`
`sudo wget https://raw.githubusercontent.com/benoitbMTL/fwb/main/pci.html`
`sudo wget https://raw.githubusercontent.com/benoitbMTL/fwb/main/config.inc.php`
`sudo mv config.inc.php /var/www/html/dvwa/config/`
`sudo rm index.html`
`sudo chmod 777 .`

`cd /var/www/html/dvwa/config/`
`sudo vi config.inc.php.dist`
`https://www.google.com/recaptcha/admin`
`$_DVWA[ 'recaptcha_public_key' ] = '6LeeCxkdAAAAAGQnDabMOJZMaDF6_ju0aOhOGt7n'; $_DVWA[ 'recaptcha_private_key' ] = '6LeeCxkdAAAAABulaKQyRv2o3bp2h1MuCuHCDYAq'; $_DVWA[ 'default_security_level' ] = 'low';`
`sudo mv config.inc.php.dist config.inc.php`
`sudo dos2unix config.inc.php`

# Setup Mariadb

`sudo mariadb`
  `create database dvwa;`
  `create user dvwa@localhost identified by 'p@ssw0rd';`
  `grant all on dvwa.* to dvwa@localhost;`
  `flush privileges;`
  `exit;`

`cd /var/www/html/dvwa`
`sudo chgrp www-data hackable/uploads`
`sudo chgrp www-data external/phpids/0.6/lib/IDS/tmp/phpids_log.txt`
`sudo chmod g+w hackable/uploads`
`sudo chmod g+w external/phpids/0.6/lib/IDS/tmp/phpids_log.txt`
`sudo chmod 777 config`
`sudo vi /etc/php/8.1/apache2/php.ini`
	`allow_url_fopen = On`
	`allow_url_include = On`
`sudo service apache2 restart`
