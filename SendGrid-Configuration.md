## Step 1: create a Sendgrid account

Choose free account and remember the username and password. You can use this to login SMTP server. But the better way is to create a new login name and password for each server.

## Step 2: create white label

One way to authorise SendGrid server to send email using your domain. Choose a subdomain like mail.santakani.com or message.santakani.com . After filling information, you will get DKIM records needed in next step.

## Step 3: domain settings of DKIM and SPF

Type  | Name          | Value                                    | TTL
------|---------------|------------------------------------------|-------
CNAME | mail          | u3408253.wl004.sendgrid.net              | 1 Hour
CNAME | s1._domainkey | s1.domainkey.u3408253.wl004.sendgrid.net | 1 Hour
CNAME | s2._domainkey | s2.domainkey.u3408253.wl004.sendgrid.net | 1 Hour
TXT   | @             | v=spf1 include:_spf.google.com include:sendgrid.net ~all | 1 Hour

## Step 4: website server settings

Edit .env:

```
MAIL_DRIVER=smtp
MAIL_HOST=smtp.sendgrid.net
MAIL_PORT=587
MAIL_USERNAME=yourusername
MAIL_PASSWORD=yourpassword
MAIL_ENCRYPTION=tls
```