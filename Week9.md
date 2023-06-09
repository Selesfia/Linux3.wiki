# Email

1. Use this [link](https://security.google.com/settings/security/apppasswords?pli=1) to connect to your gmail.
![](https://github.com/Selesfia/Linux3/blob/main/23.png) <br>
![](https://github.com/Selesfia/Linux3/blob/main/24.png) <br>

2. `$ gedit mail.rc` <br>
```
set smtp-use-starttls
set ssl-verify=ignore
set nss-config-dir=/etc/pki/nssdb/
#設定寄件者信箱
set from=jesslinehu007@gmail.com
set smtp=smtp://smtp.gmail.com:587
#設定Gmail_Smtp認證帳號
set smtp-auth-user=jesslinehu007@gmail.com
set smtp-auth-password=jhcnhqbnjfxnrfsi
set smtp-auth=login
```

3. `$ echo "Hello World" | mail -v -s "Test 1234" jesslinehu007@gmail.com` <br>
![](https://github.com/Selesfia/Linux3/blob/main/25.png) <br>

# Zabbix

1. Prepare 2 virtual machine and disable both the firewall and selinux.
```
$ systemctl stop firewalld 
$ setenforce 0
```

2. At 1st machine 
`$ yum install mariadb-server -y` <br>
`$ mysql_secure_installation` //n,y,y <br>
`$ mysql -uroot -p` <br>
```
$ create user zabbix@localhost identified by 'password';
$ grant all privileges on zabbix_db.* to zabbix@localhost;
$ quit
```

3. Go to[Zabbix](https://www.zabbix.com/download?zabbix=6.4&os_distribution=centos&os_version=8&components=server_frontend_agent&db=mysql&ws=apache) website. 
Choose this version.
![](https://github.com/Selesfia/Linux3/blob/main/26.png) <br>
Execute the command shown at below picture.
![](https://github.com/Selesfia/Linux3/blob/main/27.png) <br>
vim /etc/yum.repos.d/ <br>
`enabled=1` <br>

4. Install zabbix packages <br>
`$ dnf install zabbix-server-mysql zabbix-web-mysql zabbix-apache-conf zabbix-sql-scripts zabbix-selinux-policy zabbix-agent` <br>

5. Enter the newly created password <br>
`$ zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix`

6. Modify /etc/zabbix/zabbix_server.conf
```
DBName=zabbix_db
DBUser=zabbix
DBPassword=password
```

7. Modify /etc/opt/rh/rh-php72/php-fpm.d/zabbix.sock
```
php_value[date.timezone] = Asia/Taipei
```

8. Restart <br>
`$ systemctl restart zabbix-server zabbix-agent httpd rh-php72-php-fpm` <br>

9. Enable <br>
`$ systemctl enable zabbix-server zabbix-agent httpd rh-php72-php-fpm` <br>

10. Try to access your website uing your IP Address.

