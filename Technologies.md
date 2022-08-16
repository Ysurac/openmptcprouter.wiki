OpenMPTCProuter use:
* [OpenWrt](https://openwrt.org/)
* [MPTCP](https://www.multipath-tcp.org/)
* [shadowsocks](http://shadowsocks.org/)
* [simple-obfs](https://github.com/shadowsocks/simple-obfs)
* [Glorytun](https://github.com/angt/glorytun)
* [unbound](http://unbound.net/)
* [nginx](http://www.nginx.org/)
* [ndpi-filter](https://github.com/vel21ripn/nDPI)
* [MLVPN](https://github.com/markfoodyburton/MLVPN/tree/new-reorder)
* [SpeedtestC](https://github.com/mobrembski/SpeedTestC)

OpenMPTCP add:
* LuCI interface to Glorytun
* macvlan support to luci-mod-admin-full
* MPTCP support to shadowsocks-libev OpenWrt package and LuCI interface
* MPTCP support to luci-mod-admin-full
* simple-obfs support to shadowsocks-libev LuCI interface
* IPv6 support to shadowsocks-libev package and LuCI interface
* Quota support with an interface
* Connection tracker support with an interface
* Many more...

**How this work ?**

By default OpenMPTCProuter (OMR) use:
* ShadowSocks-libev for TCP traffic between OMR and the VPS
* Glorytun TCP for UDP and ICMP traffic
Both use MPTCP to aggregate links connections.

You can use:
* V2Ray that can use MPTCP for TCP and UDP traffic
* Glorytun UDP, it support aggregation, without the need of MPTCP
* MLVPN, support also aggregation, use UDP too, so doesn't use MPTCP
* OpenVPN TCP that use MPTCP (but it's slower than default configuration)

The VPS is needed to combine links connections and access Internet at full aggregated speed.