There is several tools available on OpenMPTCProuter to test speed :

# omr-test-speed

To test aggregated download speed:

```omr-test-speed```

To test a eth1 download speed:

```omr-test-speed eth1```

To test aggregated download speed from ovh proof server:

```omr-test-speed ovh```

_Ctrl+C to stop after at least 2 minutes to have real speed._

# omr-iperf

To test aggregated upload speed from server:

```omr-iperf```

To test aggregated download speed to server:

```omr-iperf vps -R```
_(where vps is the name of the server)_