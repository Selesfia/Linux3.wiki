# Docker

1. `$ systemctl start docker` //pull httpd to docker
2. `$ docker run -d  centos:0.01 /usr/sbin/apachectl -D FOREGROUND` 
3. `$ netstat -tunlp | grep 8080` 
4. `$ docker run -d -p 8080:80 centos:0.01 /usr/sbin/apachectl -D FOREGROUND `
5. `$ docker ps`
![](https://github.com/Selesfia/Linux3/blob/main/22.png) <br>

Host Website


To create multiple websites
```
#!/usr/bin/bash

for i in {1..5}
do
    portno=expr 8000 + $i
    docker run -d -p $portno:80 -v /home/user/myweb:/var/www/html centos:web /usr/sbin/apachectl -DFOREGROUND
done
```

The example below uses docker `ps -q` to print the IDs of all containers that have exited (--filter status=exited), and removes those containers with the docker rm command:
`$ docker rm -f $(docker ps -a -q)` <br>


