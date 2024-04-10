
You can test future releases but this can be really unstable. No support on them.

For the develop server script (same script for Debian 9/10/11/12 and Ubuntu):
```
wget -O - https://www.openmptcprouter.com/server-test/debian-x86_64.sh | KERNEL="6.1" sh
```

For kernel 6.6 You need to also use router part with kernel 6.6:
```
wget -O - https://www.openmptcprouter.com/server-test/debian-x86_64.sh | KERNEL="6.6" sh
```
For the develop router snapshot generated images: 
[https://snapshots.openmptcprouter.com/](https://snapshots.openmptcprouter.com/)

Both need to be used: the snapshot router image may need the latest server develop script.