* **What speed can I expect with a Raspberry PI 3 B ?**

On my own tests, about 85.5Mb/s using modems connected via the ethernet port. The port is limited to 100Mb/s.
![](http://www.openmptcprouter.com/img/screenshots/Screenshot_20180322_100022.png)

* **How many interfaces can be used for MPTCP ?**

The path-manager does not support more than 8 addresses per host.

* **Inactive TCP session are killed/SSH timeout after 2 minutes**

For SSH, you can modify *ServerAliveInterval* in ssh configuration.
You can also increase **IPv4 TCP Keepalive time** in the menu **System->OpenMPTCProuter->Advanced Settings**.