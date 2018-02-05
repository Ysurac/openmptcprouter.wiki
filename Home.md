
**It's in alpha state, it's not finished yet. A script to deploy the VPS part will be available soon.**


OpenMPTCProuter use MultiPath TCP to aggregate multiple Internet connections and OpenWrt.

The image can be installed on x86_64 with UEFI and Raspberry PI 3. A VPS is also needed.

## Install from pre-compiled images

You can download precompiled images from [https://www.openmptcprouter.com/](https://www.openmptcprouter.com/)

Then copy it to a sdcard:

```sh
gunzip omr-*.img.gz
dd bs=4M if=omr-*.img of=/dev/sdX conv=fsync
```

## Install the VPS

You need to have a [MPTCP](https://www.multipath-tcp.org/) kernel and [shadowsocks-libev](https://github.com/shadowsocks/shadowsocks-libev) installed on the VPS.

```sh
sudo apt-key adv --keyserver hkp://keys.gnupg.net --recv-keys 379CE192D401AB61
sudo echo 'deb http://dl.bintray.com/cpaasch/deb jessie main' >> /etc/apt/sources.list
sudo apt-get update
sudo apt-get install shadowsocks-libev linux-mptcp
```