# To optimize UDP traffic

If you have a router with enough CPU power, in System->OpenMPTCProuter, wizard tab, "Advanced settings" checkbox you can choose V2Ray instead of Shadowsocks as proxy.

Else you can try another VPN, like Glorytun UDP.

# To optimize TCP traffic

In Network->MPTCP, you can try another TCP Congestion Control. BBR2 seems to offer often a good result (available only on 64bits arch).

If you have a bad connection, you can increase TCP Syn retries.

