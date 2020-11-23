**Only Shadowsocks proxy is supported for now with multi IPs.**

If there is multiples public IP on the VPS, in Services->Shadowsocks-libev, "Rules" tab you should see something like this:

![](https://www.openmptcprouter.com/img/multiip/Screenshot_20200821_125844.png)

To enable exit on 195.xx.17 for IP 192.168.100.180 in LAN, edit like this:
![](https://www.openmptcprouter.com/img/multiip/Screenshot_20200821_125910.png)


![](https://www.openmptcprouter.com/img/multiip/Screenshot_20200821_125931.png)


![](https://www.openmptcprouter.com/img/multiip/Screenshot_20200821_125947.png)

You need to enable related ss-server:
![](https://www.openmptcprouter.com/img/multiip/Screenshot_20200821_125755.png)

You also need to enable related ss-redir:
![](https://www.openmptcprouter.com/img/multiip/Screenshot_20200821_130025.png)

It's all, IP 192.168.100.180 now exit via 195.xx.17 (Shadowsocks is used for TCP and a gre tunnel is configured for UDP,ICMP,...)


