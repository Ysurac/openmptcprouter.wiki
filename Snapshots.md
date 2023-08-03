
You can test future releases but this can be really unstable. No support on them.

For the develop server script (same script for Debian 9/10/11/12 and Ubuntu):
```
wget -O - http://www.openmptcprouter.com/server-test/debian10-x86_64.sh | sh
```

For kernel 5.15 You need to also use router part with kernel 5.15:
```
wget -O - http://www.openmptcprouter.com/server-test/debian-x86_64.sh | UPSTREAM="yes" sh
```
For kernel 6.1 You need to also use router part with kernel 6.1:
```
wget -O - http://www.openmptcprouter.com/server-test/debian-x86_64.sh | UPSTREAM6="yes" sh
```
For the develop router snapshot generated images: 
[https://download.openmptcprouter.com/develop/](https://download.openmptcprouter.com/develop/)

Both need to be used: the snapshot router image may need the latest server develop script.