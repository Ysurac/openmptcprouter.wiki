Example, if you want to block LAN IP 192.168.100.159 to access internet.

You need 2 firewalls rules, one to block proxy access (used for TCP) and one to block VPN/direct access (for UDP and when proxy is down):

![](https://www.openmptcprouter.com/img/fwblock/Screenshot_20200910_152618.png)

The rule to block access to Proxy:

![](https://www.openmptcprouter.com/img/fwblock/Screenshot_20200910_152657.png)

The rule to block access to VPN/Direct:

![](https://www.openmptcprouter.com/img/fwblock/Screenshot_20200910_152712.png)

