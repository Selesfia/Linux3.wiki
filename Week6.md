# Docker

Docker is similar in concept to Virtual Machines, except it’s much more lightweight. Instead of running an entire separate operating system (which is a massive overhead), Docker runs [containers](https://www.howtogeek.com/devops/sick-of-managing-servers-heres-how-to-get-started-with-containers-on-aws/), which use the same host operating system, and only virtualize at a software level.

![](https://github.com/Selesfia/Linux3/blob/main/a.jpeg) <br>

## Install Docker on CentOS7
1. Uninstall old versions
```
$ yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```

2. Set up the Repository <br>
`sudo yum install -y yum-utils` <br>
`sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo` <br>

3. Install Docker Engine <br>
'sudo yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin` <br>

4. Start Docker
`$ sudo systemctl start docker` <br>

## Simple Command
[Download Images](https://www.bing.com/ck/a?!&&p=85952f2c416f7f4dJmltdHM9MTY4NjE4MjQwMCZpZ3VpZD0xZjg4YTk1Zi0xM2MzLTZmYTgtM2I5Ni1hNjE5MTI2ZjZlNDkmaW5zaWQ9NTE4OQ&ptn=3&hsh=3&fclid=1f88a95f-13c3-6fa8-3b96-a619126f6e49&psq=docker+hub&u=a1aHR0cHM6Ly9odWIuZG9ja2VyLmNvbS8&ntb=1) <br>
`$ docker images` //List the most recently created images <br>
`$ docker pull centos:centos7.9.2009` <br> //pull an image from docker hub to download it
![](https://github.com/Selesfia/Linux3/blob/main/21.png) <br>
`$ docker ps` //list containers <br>
`$ docker rm` //remove one or more containers <br>