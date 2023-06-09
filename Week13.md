# Ansible

Prepare 3 virtual machine. And give each machine their own name. <br>
```
MACHINE 1
`$ hostnamectl set-hostname centos7-1`
MACHINE 2
`$ hostnamectl set-hostname centos7-2`
MACHINE 3
`$ hostnamectl set-hostname centos7-3`
```

Machine 1
`$ ssh-key` <br>
`$ ssh-keygen` <br>
`$ vim /etc/hosts` <br>
```
[Machine1 IP Address] centos7-1
[Machine2 IP Address] centos7-2
[Machine3 IP Address] centos7-3
```

`$ ssh-copy-id root@centos7-2` <br>
`$ ssh-copy-id root@centos7-3` <br>
If you execute the above command, you should be able to log in to another machine without password. <br>

`$ yum install ansible -y` <br>
`$ vim /etc/ansible/hosts` <br>
```
[server1]
192.168.48.181
[server2]
192.168.48.137

[servers]
192.168.48.181
192.168.48.137
```
`$ ansible server1 -m ping` <br>
`$ ansible servers --list-hosts` <br> 
`$ ansible servers -m command -a "uptime"` <br>
`$ ansible servers -m command -a "id user"` <br>
`$ ansible-doc -s shell` <br>
`$ ansible servers -m shell -a "chdir=/tmp cmd='echo Hi>a.txt'" ` <br>
`$ ansible servers -m shell -a "echo hi > /tmp/a.txt"` <br>
`$ ansible servers -m shell -a "chdir=/tmp create=/etc/passwd cmd='echo hi'"` <br>
`$ ansible servers -m shell -a "chdir=/tmp create=/etc/passwd@@ cmd='echo hi'"` <br>







 