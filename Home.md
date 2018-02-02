OpenMPTCProuter use MultiPath TCP to aggregate multiple Internet connections and OpenWrt.

For now, the image can be installed on x86_64 with UEFI and Raspberry PI 3. A VPS is also needed.

## Install from pre-compiled images

You can download precompiled images from [https://www.openmptcprouter.com/](https://www.openmptcprouter.com/)

Then copy it to a sdcard:

```sh
gunzip omr-*.img.gz
dd bs=4M if=omr-*.img of=/dev/sdX conv=fsync
```