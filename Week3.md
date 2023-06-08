# WebDav for File Sharing

1. Install Epel Release <br>
`$ yum install epel-release -y`

2. Install httpd <br>
`$ yum install hhtpd -y`

3. Setup WebDAV <br>
   * Check whether your httpd support the webdav <br>
`$ httpd -M | grep dav` <br>
The output should look like this. <br>
![](https://github.com/Selesfia/Linux3/blob/main/7.1.png) <br>
If not then you to re-install the httpd. Before re-install, first delete the httpd `$ yum remove httpd` and install it again.

   * Create a Directory for WebDAV <br>
`$ mkdir webdav` <br>
`$ chown -R apache:apache /var/www/html` <br>
`$ chown -R 755 /var/www/html` <br>

4. Create a virtual host for WebDAV <br>
`$ gedit /etc/httpd/conf.d/webdav.conf` <br>
```
DavLockDB /var/www/html/DavLock
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/webdav/
    ErrorLog /var/log/httpd/error.log
    CustomLog /var/log/httpd/access.log combined
    Alias /webdav /var/www/html/webdav
    <Directory /var/www/html/webdav>
        DAV On
        #AuthType Basic
        #AuthName "webdav"
        #AuthUserFile /etc/httpd/.htpasswd
        #Require valid-user
        </Directory>
</VirtualHost>
```
5. Restart httpd <br>
`$ systemctl restart httpd` <br>
You can try to access the website using your ip address as a link `http://192.168.227.207/webdav`. If success it should look like this. <br>
![](https://github.com/Selesfia/Linux3/blob/main/2023-02-22(1).png) <br>

6. Connect to Computer Hard Drive
![](https://github.com/Selesfia/Linux3/blob/main/9.png) <br>
![](https://github.com/Selesfia/Linux3/blob/main/8.png) <br>

# sed
Linux has 3 important tools : `awk`, `grep`. and `sed`. 
Below there is setting.conf file:
```
$ cat <<EOF >settings.conf
>name: Alan
>age: 18
>EOQ
``` 
Create bash shell script 
> Any file with the extension of .sh is a shell script. Shell script is a series of commands written in a file. The program executes line by line.

Execute `$ vim gen.sh` and write your bash script.
```
echo "generate a.conf"

cat <<EOQ >a.conf
name: Alan
age: 18
EOQ
```
Use bash to execute the commands and cat command to display the content of the file. <br>
![](https://github.com/Selesfia/Linux3/blob/main/10.png) <br>

Another example of shell script
Execute `$ vim test.sh` 
```
read -p "What is your name?" name
read -p "what is your age?" age

cat <<EOF >temp.sh
echo "Hi!" $name
echo "Your age is:" $age
EOF

/usr/bin/bash temp.sh
```
![](https://github.com/Selesfia/Linux3/blob/main/11.png) <br>

`$ sed 's///g' settings.conf` <br>
The above command is used to replace the content of a file.
`s` means sustitute, `g` means globally. <br>
* `$ sed 's///' settings.conf` -> only replace the content with the matching word, without changing the original file.
![](https://github.com/Selesfia/Linux3/blob/main/12.png) <br>
* `$ sed 's///g' settings.conf` -> change all of the file content.
* `$ sed -i 's///g' settings.conf` -> replace the content with the matching word, while changing the original file.
![](https://github.com/Selesfia/Linux3/blob/main/13.png) <br>