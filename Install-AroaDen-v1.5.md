You must be a linux man for install it :), you may realize that.

Working on lemp stack, ubuntu 18.10, nginx, mariadb, php, firefox 65.

Made using laravel 5.5


run in terminal:

      sudo apt-get update

      sudo apt-get install mariadb-server mariadb-client

      sudo mysql_secure_installation

When prompted, answer the questions below by following the guide.

    Enter current password for root (enter for none): Just press the Enter
    Set root password? [Y/n]: Y
    New password: Enter password
    Re-enter new password: Repeat password
    Remove anonymous users? [Y/n]: Y
    Disallow root login remotely? [Y/n]: Y
    Remove test database and access to it? [Y/n]:  Y
    Reload privilege tables now? [Y/n]:  Y

Restart MariaDB server

      sudo systemctl restart mariadb.service

install packages

      sudo apt install php-fpm php-common php-mbstring php-xmlrpc php-soap php-gd php-xml php-intl php-mysql php-cli php-zip php-curl 

      sudo apt install nginx

--------------------------------------

run in terminal:

--------------------------------------

      php -v

--------------------------------------

You should see an output like the one below:

PHP 7.2.15-0ubuntu0.18.10.1 (cli) (built: Feb  8 2019 14:54:22) ( NTS )


in /etc/php/7.2/fpm/php.ini

--------------------------------------
        cgi.fix_pathinfo=0
        file_uploads = On
        allow_url_fopen = On
        memory_limit = 256M
        upload_max_filesize = 100M
        post_max_size = 100M
        max_execution_time = 360

--------------------------------------


Restart Nginx

      sudo systemctl restart nginx.service


create a db. i use mysql-workbench

Create db aroaden. 

     charset   => utf8mb4
     collation => utf8mb4_unicode_ci


set user, pass..

        DB_DATABASE=aroaden
        DB_USERNAME=aroaden
        DB_PASSWORD=aroaden

--------------------------------------

ensure this, aroaden user permissions on aroaden db:

--------------------------------------

CREATE USER 'aroaden'@'localhost' IDENTIFIED BY 'aroaden';
 	
GRANT ALL PRIVILEGES ON aroaden.* TO 'aroaden'@'localhost';

--------------------------------------


in /etc/hosts

--------------------------------------

	127.0.0.1   localhost
	127.0.0.1   aroaden.lo

--------------------------------------

install composer

run in terminal:

--------------------------------------

	sudo curl -sS https://getcomposer.org/installer | php

	sudo mv composer.phar /usr/local/bin/composer

--------------------------------------

create folder aroaden in route /var/www/

/var/www/aroaden


download latest master branch in https://github.com/roirod/AroaDen

uncompress it in /var/www/aroaden


create .env file in /var/www/aroaden/, edit if you needed

--------------------------------------

        APP_ENV=local
        APP_DEBUG=true
        APP_KEY=
        APP_URL=http://aroaden.lo/
        APP_TIMEZONE=Europe/London
        DB_CONNECTION=mysql
        DB_HOST=127.0.0.1
        DB_DATABASE=aroaden
        DB_USERNAME=aroaden
        DB_PASSWORD=aroaden
        CACHE_DRIVER=file
        SESSION_DRIVER=file
        QUEUE_DRIVER=sync
        MAIL_DRIVER=smtp
        MAIL_HOST=mailtrap.io
        MAIL_PORT=2525
        MAIL_USERNAME=null
        MAIL_PASSWORD=null
        MAIL_ENCRYPTION=null

        REDIS_SERVER_IS_ON=false
        CREATE_DEFAULT_USERS=true
        CREATE_SYMLINKS=true

--------------------------------------

intall composer deps. run in /var/www/aroaden. run in terminal:

--------------------------------------

	sudo composer install

--------------------------------------


in /etc/nginx/sites-enabled/aroaden

--------------------------------------

        server {

          listen 80;
          
          root /var/www/aroaden/public;
          index index.php index.html index.htm;

          server_name aroaden.lo;
          
          location / {
              try_files $uri $uri/ /index.php?$query_string;
          }

          location ~ \.php$ {
              include                  fastcgi_params;
              fastcgi_keep_conn on;
              fastcgi_index            index.php;
              fastcgi_split_path_info  ^(.+\.php)(/.+)$;
              fastcgi_param PATH_INFO $fastcgi_path_info;
              fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
              fastcgi_intercept_errors on;
              fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
          }
        }

--------------------------------------

run in terminal:

--------------------------------------

	sudo ln -s /etc/nginx/sites-available/aroaden /etc/nginx/sites-enabled

--------------------------------------


run in terminal:

--------------------------------------

	sudo service nginx restart

--------------------------------------

it's not needed, but ensure that are created, create symlinks,run in terminal:

--------------------------------------

	sudo ln -s /var/www/aroaden/public/assets /var/www/aroaden/storage/app/

	sudo ln -s /var/www/aroaden/storage/app /var/www/aroaden/public/

--------------------------------------

change user, group, permissions

--------------------------------------

	sudo chmod -R 770 /var/www

	sudo chown -R www-data:www-data /var/www

--------------------------------------


check your network interfaces config. I think with that is enough, localhost. run in terminal:

--------------------------------------

	~$ sudo ip addr

	1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default 
	    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
	    inet 127.0.0.1/8 scope host lo
	       valid_lft forever preferred_lft forever
	    inet6 ::1/128 scope host 
	       valid_lft forever preferred_lft forever

--------------------------------------


if it's not, replace ip's... if it's needed. in /etc/network/interfaces

--------------------------------------

	auto ens160
	iface ens160 inet static
	address 192.168.100.21
	netmask 255.255.252.0
	gateway 192.168.100.254
	dns-nameservers 192.168.100.235

--------------------------------------

in /etc/nginx/nginx.conf, Add the following line to http section:

--------------------------------------

	client_max_body_size 100M;

--------------------------------------

in /etc/php/7.0/fpm/php.ini

--------------------------------------

	post_max_size = 100M
	upload_max_filesize = 100M

--------------------------------------


run in /var/www/aroaden/. run in terminal:

--------------------------------------

          php artisan migrate

          php artisan key:generate


--------------------------------------

run in terminal:

--------------------------------------

	sudo service php7.0-fpm restart

	sudo service nginx restart

--------------------------------------

open firefox, url: http://aroaden.lo

      usuario: admin
      contraseña: admin