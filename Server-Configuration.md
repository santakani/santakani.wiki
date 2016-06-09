# Install software

```
apache2
apache2-mod_php5
mariadb
php5
php5-openssl
php5-pdo
php5-mbstring
php5-tokenizer
```

DO NOT use Xcache
```
sudo zypper remove php5-xcache
```

# MariaDB/MySQL

## Fulltext index optimization

On GNU/Linux `/etc/my.cnf` Edit the file and add
```
[mysqld]
innodb_ft_min_token_size = 1
```

Now you can search Chinese words with only one character, like "床". See [MariaDB Doc](https://mariadb.com/kb/en/mariadb/xtradbinnodb-server-system-variables/#innodb_ft_min_token_size).

# Clone Code

```
cd /srv/www/
git clone https://github.com/santakani/santakani.com.git
```

If server has firewall, use HTTPS instead of SSH.

# Folder and file permission

Go to root directory of website and execute:

```shell
sudo chgrp -R www storage public/storage bootstrap/cache
sudo chmod -R ug+rwx storage public/storage bootstrap/cache
```

Create laravel log file:
```
sudo touch storage/logs/laravel.log
sudo chown wwwrun:www storage/logs/laravel.log
```

# Composer

```
php -r "readfile('https://getcomposer.org/installer');" > composer-setup.php
php -r "if (hash('SHA384', file_get_contents('composer-setup.php')) === '7228c001f88bee97506740ef0888240bd8a760b046ee16db8f4095c0d8d525f2367663f22a46b48d072c816e7fe19959') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

```
php composer.phar install
```

# Create .env

```
APP_ENV=production
APP_DEBUG=false
...
```
Fill database information.

# Seed up (only for test)

```
php migrate --seed
``` 

Then upload test files to `public/storage`.

# Apache

Local test server at <http://localhost:8088/>:

```apache
Listen 8088

<VirtualHost *:8088>
    ServerName localhost
    DocumentRoot /home/sign/git/santakani/public/

    # Logs
    ErrorLog /home/sign/git/santakani/storage/logs/error.log
    CustomLog /home/sign/git/santakani/storage/logs/access.log combined

    <Directory "/home/sign/git/santakani/public/">
        DirectoryIndex index.html index.php
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Production server with HTTPS <https://santakani.com/>:

```apache
LoadModule ssl_module modules/mod_ssl.so

Listen 443

<VirtualHost *:443>
   ServerName santakani.com
   DocumentRoot /srv/www/santakani
   ErrorLog /srv/www/santakani/storage/logs/error.log
   TransferLog /srv/www/santakani/storage/logs/access.log
   SSLEngine on
   SSLProtocol all -SSLv2 -SSLv3
   SSLCipherSuite ALL:!DH:!EXPORT:!RC4:+HIGH:+MEDIUM:!LOW:!aNULL:!eNULL

   SSLCertificateFile   /usr/local/apache/conf/domain.crt(it is from the apache.zip)
   SSLCertificateKeyFile  /usr/local/apache/conf/private.key
   SSLCertificateChainFile    /usr/local/apache/conf/1_root_bundle.crt(it is from the apache.zip)
   CustomLog   /usr/local/apache/logs/ssl_request_log \
    "%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"

    <Directory "/srv/www/santakani/public/">
        DirectoryIndex index.html index.php
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

> If there are several ssl-enabled vhosts, only put `Listen 443` in file `/etc/apache2/default-server.conf`.

Researt Apache:
```
sudo systemctl restart apache2
```
