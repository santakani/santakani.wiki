# Software

DO NOT use Xcache
```
sudo zypper remove php5-xcache
```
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

# Folder and file permission

Go to root directory of website and execute:

```shell
sudo chgrp -R www storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```