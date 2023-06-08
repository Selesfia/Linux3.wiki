# Docker

## Host Website Using Docker
1. `$ docker pull httpd` //pull httpd to docker
2. `$ netstat -tunlp | grep 8000` //check whether there is someone using port 8000, if someone already uses it, then you can not use it anymore
3. `$ docker run -d -p 8000:80 -v /home/user/myweb:/var/www/html --name web1 centos:web /usr/sbin/apachectl -DFOREGROUND` 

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


