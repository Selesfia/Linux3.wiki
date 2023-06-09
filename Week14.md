# Ansible Playbook

[Reference](https://github.com/istar0me/linux-note/blob/107-2/Ansible.md#ansible-playbooks) <br>

`$ vim hello.yml` <br>

---  
- hosts: server1 
  remote_user: root 

  tasks:
    - name: hello world 
      command: /usr/bin/wall hello world 
```


`$ ansible server1 -m command -a "hostname"` <br>
`$ ansible server1 -m setup | grep -A 3 -i "IP"` <br>


Error can be ignored. When an error in test.yml can be ignored, you can add || /bin/true. It means that the current program code will be executed when it fails, and it will not prevent the entire script from being executed. For example, add a new task to the test.yml just now, and execute a non-existing script /usr/bin/somecommand. Although this script fails to execute, it will execute /bin/true after the failure, so no error message will be displayed at the end 

---
- hosts: app2
  remote_user: root
  tasks:
    # 省略前方的 tasks
    - name: run a shell script
      shell: /usr/bin/somecommand || /bin/true
```

Since the result of ansible is the same no matter whether it is executed once or multiple times, even after modifying the Port of httpd, the Port remains at 80. But it can be solved through Notify and Handler. <br>

---
- hosts: app2
  remote_user: root
  tasks:
    - name: copy html 
      copy: src=/etc/httpd/conf/httpd.conf dest=/etc/httpd/conf
```

Originally app2's httpd should be on port 80. <br>
`$ ansible app2 -m shell -a "netstat -tunlp | grep httpd"` <br>
Edit `$ /etc/httpd/conf/httpd.conf` on the client side. Changed from Listen 80 to Listen 8080. Edit `$ test.yml`. <br>

---
- hosts: app2
  remote_user: root
  tasks:
    - name: copy html 
      copy: src=/etc/httpd/conf/httpd.conf dest=/etc/httpd/conf
      notify: restart httpd # new line
      start service task
  handlers: # new line
    - name: restart httpd # new line
      service: name=httpd state=started # new line
```

The restart httpd after notify will trigger the service whose name is restart httpd in handlers. <b>
Confirm that httpd on app2 changes to port 8080. <br>
`$ ansible app2 -m shell -a "netstat -tunlp | grep httpd"` <br>