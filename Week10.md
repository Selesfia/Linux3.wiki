# Zabbix

## Configure a New Host
Go to: Data collection → Hosts or Monitoring → Hosts <br>
Click on Create host to the right (or on the host name to edit an existing host) <br>
Enter parameters of the host in the form <br>
![](https://github.com/Selesfia/Linux3/blob/main/32.png) <br>

## Add Item
![](https://github.com/Selesfia/Linux3/blob/main/33.png) <br>
Go to: Data collection → Hosts <br>
Click on Items in the row of the host <br>
Click on Create item in the upper right corner of the screen <br>
Enter parameters of the item in the form <br>
```
Change the value of number 1, 2, 3 to :
1. SSH Connections
2. ssh_connections
3. 1s
```

## Trigger
![](https://github.com/Selesfia/Linux3/blob/main/34.png) <br>
Go to: Data collection → Hosts <br>
Click on Triggers in the row of the host <br>
Click on Create trigger to the right (or on the trigger name to edit an existing trigger) <br>
Enter parameters of the trigger in the form <br>
```
Change the value to 
1. ssh connections > 3
2. {centos7-3:ssh_conections.last()}>3
Keep the rest as blank
```

Access the website using you IP Address
Enter the database zabbix_db just configured, the password of the database user. <br>
![](https://github.com/Selesfia/Linux3/blob/main/28.png) <br>

Set Zabbix service related information, and go to the next step. <br>
![](https://github.com/Selesfia/Linux3/blob/main/29.png) <br>

Summarize and check whether there is any error, click finish to complete the installation. <br>
![](https://github.com/Selesfia/Linux3/blob/main/30.png) <br>

The default login account is Admin, password: zabbix. <br>
![](https://github.com/Selesfia/Linux3/blob/main/31.png) <br>