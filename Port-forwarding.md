If you want to redirect ports from the VPS to OpenMPTCProuter you need to configure GloryTUN:
![](http://www.openmptcprouter.com/img/tutorial/Screenshot_20180220_100929.png)

![](http://www.openmptcprouter.com/img/tutorial/Screenshot_20180220_101021.png)


On the VPS, you need to uncomment last lines of ```/etc/shorewall/rules``` to forward ports from the VPS to OpenMPTCProuter via GloryTUN like this:
```
DNAT        net     vpn:10.0.0.2      tcp     1-64999
DNAT        net     vpn:10.0.0.2      udp     1-64999
```

And restart shorewall:
```
systemctl restart shorewall
```