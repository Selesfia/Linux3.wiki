# Server Farm
Also known as cluster, is a large number up to thousands of servers grouped together to provide better functionality and accessibility. The servers can provide backup for each other in case of individual system failure.

# How to Host Website Using IPv6
Before you can set up the website using IPv6, first you have to check if your connection support IPv6 or not using this [website](https://test-ipv6.com/index.html). If you have IPv6 it should look like this.
![](https://github.com/Selesfia/Linux3/blob/main/2023-02-15(1).png)
Next, open your virtualbox and set your network as `bridged adapter`. And please only enable 1 adapter.
![](https://github.com/Selesfia/Linux3/blob/main/1.png)

At vbox check your IPv6 address by typing `ifconfig` on your terminal.
![](https://github.com/Selesfia/Linux3/blob/main/2.png)

Next, start installing Apache and input some command: <br>
`$ sudo yum install httpd //install httpd server`<br>
`$ sudo systemctl start httpd //start the httpd server`<br>
`$ sudo systemctl stop firewalld //stop firewall`<br>
`$ sudo setenforce 0 //disable selinux`<br>

You should be able to check your website by typing your IPv6 as a link `[2001:b400:e709:1a8:c6bd:6145:d4b5:911b]` . If you can access it then you can sign in at [dynv6](https://dynv6.com/), go to My Zone and create new zone and enter your IPv6 address. Then try to access the website with the link that you just made. For example `yourdamainname.dynv6.net`. If you can access it, then it means that you have successfully host website using dynv6.

![](https://github.com/Selesfia/Linux3/blob/main/3.png)
![](https://github.com/Selesfia/Linux3/blob/main/2023-02-15(3).png)




