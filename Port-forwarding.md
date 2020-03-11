You need to have Glorytun configured on OpenMPTCProuter. If you want to do this manually follow this [guide](https://github.com/Ysurac/openmptcprouter/wiki/Glorytun-configuration).


# Redirect all ports from VPS to OpenMPTCProuter
Use the checkbox in **System**->**OpenMPTCProuter** then *Advanced settings* tab.

# OpenMPTCProuter configuration
Example to redirect port 80 from the VPS to the IP 192.168.100.3 on the network:

First we have to forward the port. Add a new forward rule:
![](http://www.openmptcprouter.com/img/forward/Screenshot_20200311_143605.png)
Configure it like this:
![](http://www.openmptcprouter.com/img/forward/Screenshot_20200311_143626.png)

It's a webserver, we need SNAT here. A a new SNAT rule:
![](http://www.openmptcprouter.com/img/forward/Screenshot_20200311_144105.png)
Configure it like this:
![](http://www.openmptcprouter.com/img/forward/Screenshot_20200311_144120.png)