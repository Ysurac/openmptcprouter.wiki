
**It's in alpha state, documentation is not finished yet.**

_**Official site: https://www.openmptcprouter.com/**_

OpenMPTCProuter use MultiPath TCP (MPTCP) to aggregate multiple Internet connections (4G,ADSL,VDSL,fiber,Starlink,...) and OpenWrt.
Connections must have a latency < 500ms for now.

If MPTCP is not supported, OpenMPTCProuter can also use [MQVPN](https://github.com/mp0rta/mqvpn), [Multi-link VPN (MLVPN)](https://github.com/markfoodyburton/MLVPN/commits/new-reorder) or [Glorytun UDP](https://github.com/angt/glorytun) with multipath support.

The image can be installed on x86, x86_64 with UEFI, Raspberry PI 2B/3B/3B+/4B/5, Linksys WRT3200ACM/WRT32X,...
 
**A VPS with Debian 9/10/11/12/13 is also required.**

![](https://www.openmptcprouter.com/img/openmptcprouter.svg)