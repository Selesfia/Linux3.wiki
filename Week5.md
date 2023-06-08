# DNS

How to setup DNS server
`$ netstat -tunlp | grep 53` to make sure that port 53 is empty. (nobody use the port). If somebody occupy port 53, `$ kill -9 1834`.
`$ setenforce 0` make sure selinux is disable. <br>
`$ ping youripaddress` make sure that your computer can communicate with linux. <br>
`$ yum install bind bind-chroot bind-utils` <br>
`$ cd /etc/` <br>
`$ gedit /etc/named.conf` <br>
```
options {
        listen-on port 53 {any;};
        listen-on-v6 port {any;};
        directory       "/var/named ;
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem stats.txt";
        recursing-file  "/var/named/data/named.recursing";
        secroots-file   "/var/named/data/named.secroots";
        allow-query     {any;};
```
`$ systemctl restart named` <br>
`$ systemctl status named` <br>

Tools to get ip address or domain name
 * dig //for retrieving information about DNS name servers <br>
`$ dig www.nqu.edu.tw` <br>
![](https://github.com/Selesfia/Linux3/blob/main/20.png) <br>
 * host //used to find the IP address of a particular domain name or if you want to find out the domain name of a particular IP address <br>
`$ host www.nqu.edu.tw` <br>
![](https://github.com/Selesfia/Linux3/blob/main/19.png) <br>
 * man //provides a detailed view of the command which includes NAME, SYNOPSIS, DESCRIPTION, OPTIONS, EXIT STATUS, RETURN VALUES, ERRORS, FILES, VERSIONS, EXAMPLES, AUTHORS