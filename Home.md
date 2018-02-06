
**It's in alpha state, documentation is not finished yet.**


OpenMPTCProuter use MultiPath TCP to aggregate multiple Internet connections and OpenWrt.

The image can be installed on x86_64 with UEFI and Raspberry PI 3. A VPS is also needed.

## Install from pre-compiled images

You can download precompiled images from [https://www.openmptcprouter.com/](https://www.openmptcprouter.com/)

### For Raspberry PI 3
Download the image, then copy it to a sdcard:

```sh
gunzip omr-*.img.gz
dd bs=4M if=omr-*.img of=/dev/sdX conv=fsync
```

## Install the VPS

You need to have a [MPTCP](https://www.multipath-tcp.org/) kernel and [shadowsocks-libev](https://github.com/shadowsocks/shadowsocks-libev) installed on the VPS.

### On Debian

```sh
sudo apt-get install apt-get install dirmngr
sudo apt-key adv --keyserver hkp://keys.gnupg.net --recv-keys 379CE192D401AB61
sudo echo 'deb http://dl.bintray.com/cpaasch/deb jessie main' >> /etc/apt/sources.list
sudo apt-get update
sudo apt-get install linux-mptcp
sudo sh -c 'printf "deb http://deb.debian.org/debian stretch-backports main" > /etc/apt/sources.list.d/stretch-backports.list'
sudo apt update
sudo apt -t stretch-backports install shadowsocks-libev
```

### Configure Shadowsocks

In _/etc/shadowsocks-libev_:
```json
{
    "server":["[::0]", "0.0.0.0"],
    "server_port":65101,
    "local_port":1081,
    "password":"MySecretPassword",
    "timeout":120,
    "method":"aes-256-cfb",
    "verbose":2,
    "prefer_ipv6": true,
    "fast_open": true
}
```
Put this file in _/etc/sysctl.d/_: [Shadowsocks sysctl](https://github.com/Ysurac/openmptcprouter-feeds/raw/master/shadowsocks-libev/files/shadowsocks.conf) and then ```sudo sysctl --system```

### Run shadowsocks

```sh
systemctl start shadowsocks-libev-server@config.service
```