# Precompiled images

You can download precompiled images from [https://www.openmptcprouter.com/](https://www.openmptcprouter.com/)

### For Raspberry PI 2/3

**You don't need ethernet adapters, only a switch is enough. Modems doesn't need to be directly connected to RPI ethernet port.**

Download the image, then copy it to a sdcard:

```sh
gunzip openmptcprouter-*.img.gz
dd bs=4M if=openmptcprouter-*.img of=/dev/sdX conv=fsync
```

The Raspberry PI is then available at ip 192.168.100.1


### For Banana PI BPI-R2

_Wifi is not yet supported and the build is experimental._

Download the image, then copy it to a sdcard:

```sh
gunzip openmptcprouter-*.img.gz
dd bs=4M if=openmptcprouter-*.img of=/dev/sdX conv=fsync
```

The Banana PI BPI-R2 is then available at ip 192.168.100.1


### For Virtualbox
Set one interface as a Intel PRO/1000 MT set to bridge with promiscous mode enabled.
