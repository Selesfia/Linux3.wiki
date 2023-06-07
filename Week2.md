# How to Enable HTTPs on Apache

After hosting website using IPv6, in this week lesson we will try to use HTTPS to secured our website.

## Step 1 Make sure that both of your IPv6 address are the same.
![](https://github.com/Selesfia/Linux3/blob/main/4.png)  

## Step 2 Install Certbot
We need to install `Certbot` and enable the `mod_ssl` Apache module on the server. By default, Certbot package is not available in the CentOS 7, so we need to enable `epel-release` first. <br>
`$ sudo yum install epel-release mod_ssl certbot`

## Step 3 Apply IPv6 Certificate
Execute `$ sudo certbot certonly --webroot -w /var/www/html -d selesfia1.dynv6.net --email huzhenen0110@gmail.com --agree-tos`. <br>
Change `selesfia1.dynv.net` and `huzhenen0110@gmail.com`to your own domain name and email. If you fail to apply the certificate, you can go to this [website](https://www.snel.com/support/install-lets-encrypt-centos-7/) and install Let's Encrypt by executing `$ yum install python-certbot-apache`. After installing we can start to apply for certificate again. <br>
`$ certbot --apache -d selesfia1.dynv6.net`. Change `selesfia1.dynv.net` with your own domain name. <br>

The output should be like this : <br>
![](https://github.com/Selesfia/Linux3/blob/main/5.png) <br>
Input number `3` and if you have successfully obtained the certificate the output should look like this.<br>
![](https://github.com/Selesfia/Linux3/blob/main/6.png)

## Step 4 Modify ssl.conf File
Modify `ssl.conf` file by running `$ vim /etc/httpd/conf.d/ssl.conf`. You have to change 3 file path : `SSLCertificateFile`, `SSLCertificateKeyFile` and `SSLCACertificateFile`.

Example: <br>
`SSLCertificateFile /etc/letsencrypt/live/selesfia1.dynv6.net/cert.pem` <br>
`SSLCertificateKeyFile /etc/letsencrypt/live/selesfia1.dynv6.net/privkey.pem` <br>
`SSLCACertificateFile /etc/letsencrypt/live/selesfia1.dynv6.net/fullchain.pem` <br>

## Step 5 Restart httpd
`$ systemctl restart httpd`. After executing, you can try to access the website again. If you success the website should look like this. <br>
![](https://github.com/Selesfia/Linux3/blob/main/2023-02-20%EF%BC%882%EF%BC%89.png)