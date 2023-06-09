# Zabbix

[Reference](https://www.yuque.com/fenghuo-tbnd9/ffmkvs/pspogt) <br>
Open your webstite by inputting [your IP Address]. <br>
`$ zabbix_get -s [your IP Address] -p 10050 -k "system.hostname" <br>

## Add Item
Path: configuration--->host--->monitoring item--->create monitoring item.
![](https://github.com/Selesfia/Linux3/blob/main/b.png) <br>
Input the value as shown below:
```
1. CPU Utilization Rate
2. system.cpu.util[,idle]
3. Unit %
4. Update Interval 1s
5. Click Add
```
![](https://github.com/Selesfia/Linux3/blob/main/c.png) <br>

Click `Test` to see if the data can be obtained.
![](https://github.com/Selesfia/Linux3/blob/main/d.png) <br>

## Add Preprocessing
100 - system.cpu.util[,idle], is the real CPU usage. Set as follows: return 100 - value. <br>
![](https://github.com/Selesfia/Linux3/blob/main/e.png) <br>

Then click `Get Value and Test`. <br>
![](https://github.com/Selesfia/Linux3/blob/main/f.png) <br>

## Add Trigger
Path: configuration--->host--->trigger--->create trigger. <br>
![](https://github.com/Selesfia/Linux3/blob/main/g.png) <br>

Change the value <br>
```
1. CPU_Utilization_rate>5%in_one_minute
3. {CNSP:system.cpu.util[,idle].last(1m)}>=5
```
![](https://github.com/Selesfia/Linux3/blob/main/h.png) <br>

![](https://github.com/Selesfia/Linux3/blob/main/123.jpg) <br>