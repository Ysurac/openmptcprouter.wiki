
**It's in alpha state, documentation is not finished yet.**


OpenMPTCProuter use MultiPath TCP to aggregate multiple Internet connections and OpenWrt.

The image can be installed on x86_64 with UEFI and Raspberry PI 3. A VPS is also needed.

# Install from pre-compiled images

You can download precompiled images from [https://www.openmptcprouter.com/](https://www.openmptcprouter.com/)

### For Raspberry PI 3
Download the image, then copy it to a sdcard:

```sh
gunzip omr-*.img.gz
dd bs=4M if=omr-*.img of=/dev/sdX conv=fsync
```

# Install the VPS

You need to have a [MPTCP](https://www.multipath-tcp.org/) kernel and [shadowsocks-libev](https://github.com/shadowsocks/shadowsocks-libev) installed on the VPS.

## Automatically
### On Debian 9 Stretch

```sh
wget -O - http://www.openmptcprouter.com/server/debian9-x86_64.sh | sh
```

# Manually
### On Debian 9 Stretch

As root:
```sh
apt-get update
apt-get install dirmngr
apt-key adv --keyserver hkp://keys.gnupg.net --recv-keys 379CE192D401AB61
echo 'deb http://dl.bintray.com/cpaasch/deb jessie main' >> /etc/apt/sources.list
apt-get update
apt-get install linux-mptcp
sh -c 'printf "deb http://deb.debian.org/debian stretch-backports main" > /etc/apt/sources.list.d/stretch-backports.list'
apt update
apt -t stretch-backports install shadowsocks-libev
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
    "fast_open": true,
    "reuse_port": true,
    "mptcp": true
}
```
To optimize shadowsocks, as root:
```sh
wget -O /etc/sysctl.d/90-shadowsocks.conf https://www.openmptcprouter.com/server/shadowsocks.conf
sysctl --system
```

### Run shadowsocks

As root:
```sh
systemctl start shadowsocks-libev-server@config.service
```