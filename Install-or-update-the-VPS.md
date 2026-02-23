
You need to have a [MPTCP](https://www.multipath-tcp.org/) kernel,[shadowsocks-libev](https://github.com/shadowsocks/shadowsocks-libev), [shadowsocks-go](https://github.com/database64128/shadowsocks-go), V2Ray, XRay, Glorytun, and a few services installed on the VPS. The VPS script will install and configure them  for you.

Tested and working on (in alphabetical order, this is **not** a recommendation list):
* [Amazon AWS](https://aws.amazon.com) port range 0-65535 in UDP, TCP and ICMP must be opened (US, ZA, HK, CA, UK, BR, BH, IT, IE, DE, JP,...)
* [Aruba Cloud](https://www.arubacloud.com/) (some transfer limits) (IT, CZ, FR, DE, UK, PL)
* [Avoro](https://avoro.eu) (DE)
* [BuyVM](https://buyvm.net/) no transfer limit, speed limited to 1000Mb/s (US, LU)  _(there is some issue with the script on this provider)_
* [Digital Ocean](https://m.do.co/c/459e3382ecf8) (some transfer limits) (US, NL, SG, UK, DE, CA, IN)
* ~~[fastpipe.io](https://www.fastpipe.io) (GERMANY)~~ _(there is some issue with the script on this provider)_
* [Firstheberg](https://www.firstheberg.com/fr/vps-kvm-ssd-windows-linux) VPS (no transfer limit, speed limited to 200Mb/s) (FR) _(Partition / go Read Only sometimes, a reboot fix the issue)_
* [Google Cloud Platform](https://cloud.google.com/) port range 0-65535 in UDP, TCP and ICMP must be opened (US, CA, BR, FI, BE, UK, NL, DE, SW, TW, HK, JP, SG, AU,...)
* [Hetzner](https://www.hetzner.com/) Transfer limit to 20TB (DE, FI)
* [Hosterlabs](https://hosterlabs.net/) No transfer limit, speed limited to 200Mb/s with 500Mb/s burst (CA)
* [Hostworld](https://hostworld.uk/) no transfer limit (UK, US)
* [HT-Hosting](https://ht-hosting.de) transfer limit from 3TB to unlimited, port speed 10Gb/s with 1Gb/s guaranteed (DE)
* [Infomaniak](https://www.infomaniak.com) no transfer limit, speed limit from 500Mb/s to 25Gb/s (CH)
* [Ionos](https://www.ionos.fr) No transfer limit, speed limited to 1Gb/s, port 25 blocked (FR,DE,ES,UK,US)
* [Kamatera](https://www.kamatera.com/) transfer limit from 1TB to 5TB (CA,DE,HK,IL,UK,US,NL)
* [Linode](https://www.linode.com/) transfer limit from 1TB to 20TB, speed from 1Gb/s to 12Gb/s (CA, DE, IN, UK, US, JP, SG, AU)
* [Lunanode](https://www.lunanode.com) transfer limit from 1TB to 10TB, speed limited to 100Mb/s (CA, FR)
* [Milkywan](https://milkywan.fr) IPv4 option is required (No traffic limit, port speed 10Gb/s) (FR)
* [MVPS](https://www.mvps.net/) some SMTP limits (transfer limit from 3TB to 60TB, speed limited to 70Mb/s or 100Mb/s) (DE, FR, GR, NL, SE, UK)
* [OVH](https://www.ovh.com/fr/vps/vps-ssd.xml)/[Kimsufi](https://www.kimsufi.com/fr/vps-ssd.xml) (no transfer limit, speed limited to 100Mb/s-2Gb/s) (FR, CA, PL, DE, UK, AU, SG)
* [Sapinet](https://sapinet.fr/) (No traffic limit, port speed 10Gb/s) (FR)
* [Scaleway](https://www.scaleway.com/virtual-cloud-servers/) recent VPS Virtual SSD Cloud Servers (not BareMetal SSD Cloud Servers and not Arm) with local boot enabled, all ports used by SMTP are blocked by default, can be unblocked (No traffic limit, speed limited to 100-400Mb/s) (FR)
* [Tiktalik](https://tiktalik.com) (transfer limit 2TB, speed limited to 100Mb/s) (PL)
* [Vultr](https://www.vultr.com/?ref=7979291) Cloud Compute VC2 (transfer limit, port speed 1Gb/s) some ports are blocked : https://www.vultr.com/docs/what-ports-are-blocked (US, FR, SG, NL, UK, DE, AU, CA, JP, KR)



The VPS/server need to have the lowest latency as possible with your connections.

Should work on most x86_64 KVM VPS (you need to be able to boot from local kernel) with at least 1024Mo RAM.

**Can't work with OpenVZ, LXC VPS or in Docker** (or host need to have the MPTCP patched kernel).

Work with all dedicated server.

## Install/Update
Use Debian 10 Buster, Debian 11 Bullseye, Debian 12 Bookworm or Debian 13 x86_64 or ARM **(recommended)**

_This will update Debian to Debian 13 on installation._

If you want IPv6, configure it on the server before running the script.

Connect with SSH on your server, using ssh command under Linux or [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) under windows for example.

You may need to update your server:
```sh
apt-get update && apt-get upgrade
```

Then, as root:
```sh
wget -O - https://www.openmptcprouter.com/server/debian-x86_64.sh | KERNEL="6.12" sh
```
or (in case of failure)
```sh
wget https://www.openmptcprouter.com/server/debian-x86_64.sh
KERNEL="6.12" sh debian-x86_64.sh
```

In case it's not working, you can try snapshot script: [[Snapshots]]

If you want to use legacy MPTCP:

For kernel 5.4 **You need to also use router part with kernel 5.4, it's not the default image**:
```sh
wget -O - https://www.openmptcprouter.com/server/debian-x86_64.sh | KERNEL="5.4" sh
```

**If you have a certificate error, try: ```apt-get install -y ca-certificates && sed -i '/^mozilla\/DST_Root_CA_X3/s/^/!/' /etc/ca-certificates.conf && update-ca-certificates -f```**

The script will install and configure mptcp kernel, shadowsocks, glorytun and shorewall (as firewall).
Key for shadowsocks and glorytun are generated by the script.

* SSH port is changed to 65222 (TCP)
* Shadowsocks port is 65101 (TCP & UDP)
* Shadowsocks-Rust port is 65280 (TCP & UDP)
* Glorytun port is 65001 (TCP & UDP)
* OMR JSON admin is 65500 (TCP)
* OpenVPN port is 65301 (TCP)
* MLVPN ports are 65201-65208 (UDP)
* Iperf3 on port 65400 (TCP & UDP)
* DSVPN port is 65401 (TCP)
* V2Ray port is 65228, 65229, 65230 and 65231 (TCP)
* Xray port is 65248, 65249, 65250, 65251, 65252 and 443 when VLESS-Reality is used (TCP)
* Wireguard port is 65311 & 65312 (UDP)
* ICMP mustn't be blocked

You can also open range 65000-65535.

After install, keys are saved in ```/root/openmptcprouter_config.txt```

**VPS MUST be rebooted after installation.**

## Update
To update, you have to download and run the script again. Keys will be preserved.

## Files used by script

All files available here: https://github.com/Ysurac/openmptcprouter-vps

