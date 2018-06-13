You need to have Glorytun configured on OpenMPTCProuter. If you want to do this manually follow this [guide](https://github.com/Ysurac/openmptcprouter/wiki/Glorytun-configuration).


# VPS configuration
On the VPS, you need to uncomment last lines of ```/etc/shorewall/rules``` to forward ports from the VPS to OpenMPTCProuter via GloryTUN,MLVPN or OpenVPN like this:
```
DNAT        net     vpn:$OMR_ADDR      tcp     1-64999
DNAT        net     vpn:$OMR_ADDR      udp     1-64999
```

And restart shorewall:
```
systemctl restart shorewall
```

# OpenMPTCProuter configuration
Example to redirect port 80 from the VPS to the IP 192.168.100.3 on the network:

First we have to forward the port. Add a new forward rule:
![](http://www.openmptcprouter.com/img/forward/Screenshot_20180606_154138.png)
Configure it like this:
![](http://www.openmptcprouter.com/img/forward/Screenshot_20180606_153757.png)

It's a webserver, we need SNAT here. A a new SNAT rule:
![](http://www.openmptcprouter.com/img/forward/Screenshot_20180606_154227.png)
Configure it like this:
![](http://www.openmptcprouter.com/img/forward/Screenshot_20180606_155056.png)