# Docker File

## Build Docker Image Using DockerFile
1. `$ mkdir test-dockerfile` <br>
2. `$ gedit Dockerfile` <br>
```
FROM centos:centos7.9.2009
RUN yum -y install httpd
EXPOSE 80
ADD index.html /var/www/html 
```
3. `$ cd test-filedocker/`
4. `$ echo "Selesfia" > index.html`
5. `$ mv ../Dockerfile` 
6. `$ docker build -t Selesfia:httpd .`

## Install Docker-Compose
[Reference](https://vocus.cc/article/5fbc6e73fd897800016cc9f6)

1. `$ curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose` <br>
2. `$ chmod +x /usr/local/bin/docker-compose` <br>
3. `$ docker-compose --version` <br>
4. `$ vim docker-compose.yml` <br>
```
version: '3'
services:
  web: 
    image: "Selesfia:httpd"
    ports: 
      - "8899:80"
    command: "/usr/sbin/apachectl -DFOREGROUND"
```

# Jumpserver
is a system on a network used to access and manage devices in a separate security zone, and jumpserver can help us record all of the activity including all our id and password. 

## Install Jumpserver
`$ sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose` <br>
Give permission `$ sudo chmod +x /usr/local/bin/docker-compose` <br>
`git clone --depth=1 https://github.com/wojiushixiaobai/Dockerfile.git` <br>
`cd Dockerfile` <br>
`cp config_example.conf .env` <br>
`gedit .env change DOCKER_SUBNET=172.20.0.0/16` <br>
`docker-compose -f docker-compose-redis.yml -f docker-compose-mariadb.yml -f docker-compose.yml up` <br>
`docker rm -f $(docker ps -a -q)` <br>
`docker-compose down` <br>
`docker -a` <br>
`docker rm -f docker ps -a -q` <br>



