This guide shows how to create a fresh new server and deploy code. To run local server for testing and development, see [[Development Environment]].

## Create a base system

This system only supports GNU/Linux servers. You can either create a VPS or use your own machine. We use openSUSE as example here.

You got:

- operating system
- root password
- ssh access or direct access

## Install software

- apache2
- apache2-mod_php5
- mariadb
- mariadb-client
- mariadb-tools
- php5
- php5-ctype (localization)
- php5-curl (composer download packages)
- php5-imagick (image process)
- php5-intl (localization)
- php5-json (JSON encode/decode)
- php5-mbstring (unicode)
- php5-mcrypt (encryption)
- php5-mysql (database connection)
- php5-opcache (object cache, performance)
- php5-openssl (server to server communication)
- php5-pdo (database connection)
- php5-phar (run composer.phar)
- php5-tokenizer (code analyzing)
- SuSEfirewall2 (security)
- git (deploy code)
- nodejs (frontend build)

**DO NOT USE**

- php5-xcache (cause failure)
- phpMyAdmin (security issues)
- WordPress, MediaWiki or Webshop application on the same server (security issues)

## Firewall setup

Rules:

- Enable 80 (apache) and 443 (apache-ssl).
- Enable 22 (ssh) but only allow trusted IP address access.

Edit SuSEfirewall config file:

```shell
vi /etc/sysconfig/SuSEfirewall2
```

SuSEfirewall configuration file example:

```ini
FW_CONFIGURATIONS_EXT="apache2 apache2-ssl"

...

FW_SERVICES_ACCEPT_EXT="177.98.230.11/24,tcp,22 177.98.154.98/24,tcp,22"
```

Note: 177.98.230.11/24 is IP range from 177.98.230.0 to 177.98.230.255. You can add your home IP range and company IP range, separated by whitespaces.

Start SuSEfirewall2:

```shell
systemctl start SuSEfirewall2
systemctl enable SuSEfirewall2
```

## SSH limits

Though firewall rules have prevented most outside SSH attacks from untrusted IP, we still need to keep in mind that using root login is not safe. Root user has too much power to change everything. But usually we do not need these power. A normal user can avoid some mistakes.

Step 1. Create a user, make home folder to website folder.

```shell
useradd -g users -p <password> -d /srv/www/santakani -m rabbit
```

Step 2. Give user sudo permission.

```shell
visudo
```

Change to:

```
root    ALL=(ALL)       ALL
rabbit  ALL=(ALL)       ALL
```

Step 3. Disable root ssh login.


```shell
vi /etc/ssh/sshd_config
```

Change to:

```
PermitRootLogin no

...

AllowUsers rabbit
```

Step 4. Logout and reboot server.

Next time you can login with new user "rabbit".

## MariaDB/MySQL

### Initial setup

```
systemctl start mysql
systemctl enable mysql

mysql_secure_installation
```

### Fulltext index optimization

On GNU/Linux `/etc/my.cnf` Edit the file and add
```
[mysqld]
innodb_ft_min_token_size = 1
```

Then you need to restart MariaDB and rebuild all fulltext index.

Now you can search Chinese words with only one character, like "床". See [MariaDB Doc](https://mariadb.com/kb/en/mariadb/xtradbinnodb-server-system-variables/#innodb_ft_min_token_size).

### Create database and user

Login with root and enter `mysql` database:

```shell
mysql -u root -p mysql
```

Create new database and user:

```SQL
CREATE DATABASE santakani;
GRANT ALL ON santakani.* TO rabbit@localhost IDENTIFIED BY '<password>';
quit
```

Test new user and database:

```shell
mysql -u rabbit -p santakani
```

## PHP

Upload large image need to extend file upload and post size of PHP.

```
sudo vi /etc/php5/apache2/php.ini
```

```ini
; Maximum allowed size for uploaded files.
upload_max_filesize = 32M

...

; Must be greater than or equal to upload_max_filesize
post_max_size = 32M
```

## Website Installation

### Clone Code

```
cd /srv/www/
sudo mkdir santakani
sudo chown rabbit:users santakani
git clone https://github.com/santakani/santakani.com.git santakani
```

### Folder and file permission

Storage folders, which are can be R/W by apache(wwwrun:www) and cmmand line(rabbit:users), has a permission of 775 (folders) or 664 (files). Owner is rabbit, group is www -- rabbit:www.

```
touch storage/logs/laravel.log
mkdir public/storage

sudo chgrp -R www storage public/storage bootstrap/cache
sudo chmod -R ug+rwx storage public/storage bootstrap/cache
```

Now these folders can be read & write by rabbit user (cli) and www group (web).

But new files and folders uploaded/created will still belong to wwwrun:www/rabbit:users. You can run this command before modify files:

```
php artisan reset-file-permission rabbit www
```

First parameter is the user name you are using. Second parameter is the group of apache. You need to provide **root** password.

### Composer

See <https://getcomposer.org/download/>

```
php composer.phar install
```

### NPM and Gulp

```
npm install
sudo npm install --global gulp-cli
gulp --production
```

### .env

```shell
# Create configuration from template
cp .env.example .env
# Generate application key
php artisan key:generate
```

Manually modify:

```
APP_ENV=production
APP_DEBUG=false
...
```
Fill database information.

### Database build

For test:
```shell
php migrate --seed
``` 

for production:

```shell
php migrate
```

## Apache

### Prepare SSL key and certification

```shell
openssl req -newkey rsa:2048 -nodes -keyout santakani.com.key -out santakani.com.csr
```

Copy the content of `santakani.com.csr` and certify it on [StartSSL](https://www.startssl.com/) website. **NOTE**: you can request a single certificate for both santakani.com and www.santakani.com.

Download certification files, now you have:

1. santakani.com.key (private key, keep it as a secret!)
2. santakani.com.csr (public key)
3. santakani.com.crt (certification)
4. root_bundle.crt (certification chain)

### Enable rewrite mod and SSL

```shell
a2enmod rewrite
a2enmod ssl
a2enflag SSL
```

### Virtual host configuration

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
<VirtualHost *:80>
    ServerName santakani.com
    ServerAlias www.santakani.com
    ServerAdmin contact@santakani.com

    DocumentRoot /srv/www/santakani/public

    ErrorLog /srv/www/santakani/storage/logs/error.log
    CustomLog /srv/www/santakani/storage/logs/access.log combined

    HostnameLookups Off

    UseCanonicalName Off

    ServerSignature On

    Redirect permanent / https://santakani.com/

</VirtualHost>


<IfDefine SSL>
<IfDefine !NOSSL>

<VirtualHost *:443>

    ServerName santakani.com
    ServerAlias www.santakani.com
    ServerAdmin contact@santakani.com

    DocumentRoot "/srv/www/santakani/public"

    ErrorLog /srv/www/santakani/storage/logs/error.log
    CustomLog /srv/www/santakani/storage/logs/access.log combined

    HostnameLookups Off

    UseCanonicalName Off

    ServerSignature On

    SSLEngine on

    SSLCertificateFile /etc/apache2/ssl.crt/santakani.com.crt
    SSLCertificateKeyFile /etc/apache2/ssl.key/santakani.com.key
    SSLCertificateChainFile /etc/apache2/ssl.crt/root_bundle.crt

    CustomLog /srv/www/santakani/storage/logs/ssl.log ssl_combined

    <Directory "/srv/www/santakani/public">
        DirectoryIndex index.html index.php
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

</VirtualHost>

</IfDefine>
</IfDefine>
```

Researt Apache:
```
sudo systemctl restart apache2
```
