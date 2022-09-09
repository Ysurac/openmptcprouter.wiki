
**It's in alpha state, documentation is not finished yet.**

_**Official site: https://www.openmptcprouter.com/**_

OpenMPTCProuter use MultiPath TCP (MPTCP) to aggregate multiple Internet connections (4G,ADSL,VDSL,fiber,Starlink,...) and OpenWrt.
Connections must have a latency < 500ms for now.

If MPTCP is not supported, OpenMPTCProuter can also use [Multi-link VPN (MLVPN)](https://github.com/markfoodyburton/MLVPN/commits/new-reorder) or [Glorytun UDP](https://github.com/angt/glorytun) with multipath support.

The image can be installed on x86, x86_64 with UEFI, Raspberry PI 2B/3B/3B+/4B, Linksys WRT3200ACM/WRT32X, Teltonika RUTX12 and Banana PI BPI-R2.
 
**A VPS with Debian 9/10/11 or Ubuntu 18.04/20.04 LTS is also required.**

![](https://www.openmptcprouter.com/img/openmptcprouter.svg)