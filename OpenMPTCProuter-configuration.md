Examples for an ADSL connection and a 4G connection.

# Boxes
Disable DHCP on the ADSL box and set it to IP `192.168.10.1`

Disable DHCP on the 4G router and set it to IP `192.168.11.1`

# OpenMPTCProuter
OpenMPTCProuter web interface is accessible at http://192.168.100.1/

Default user _root_ with empty password.


Set wan1 to fixed IP `192.168.10.2`:
![](http://www.openmptcprouter.com/img/tutorial/Screenshot_20180217_155958.png)

Set wan2 to fixed IP `192.168.11.2`:
![](http://www.openmptcprouter.com/img/tutorial/Screenshot_20180217_155656.png)

Configure shadowsocks:
![](http://www.openmptcprouter.com/img/tutorial/Screenshot_20180217_160220.png)
Edit local instance and enable it, then enable shadowsocks Redir Rules:
![](http://www.openmptcprouter.com/img/tutorial/Screenshot_20180220_140152.png)

If you want to redirect ports from the VPS to OpenMPTCProuter you need to configure GloryTUN:
![](http://www.openmptcprouter.com/img/tutorial/Screenshot_20180220_100929.png)
![](http://www.openmptcprouter.com/img/tutorial/Screenshot_20180220_101021.png)

You can now set IP 192.168.100.1 as gateway of your clients or enable DHCP server on lan interface.