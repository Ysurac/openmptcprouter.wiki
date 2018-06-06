You need to have Glorytun configured on OpenMPTCProuter. If you want to do this manually follow this [guide](https://github.com/Ysurac/openmptcprouter/wiki/Glorytun-configuration).


On the VPS, you need to uncomment last lines of ```/etc/shorewall/rules``` to forward ports from the VPS to OpenMPTCProuter via GloryTUN like this:
```
DNAT        net     vpn:10.0.0.2      tcp     1-64999
DNAT        net     vpn:10.0.0.2      udp     1-64999
```

And restart shorewall:
```
systemctl restart shorewall
```