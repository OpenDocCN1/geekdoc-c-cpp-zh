```
28 bytes from 142.250.187.238 to 192.168.1.87: icmp_seq=2
ttl=117 time=16 ms
28 bytes from 142.250.187.238 to 192.168.1.87: icmp_seq=3
ttl=117 time=20 ms
uart:~$
```

To ping a PC on a Wi-Fi network, turn the private firewall off (for testing purposes) and then try to ping:

```
uart:~$ net ping 192.168.1.86
PING 192.168.1.86
28 bytes from 192.168.1.86 to 192.168.1.87: icmp_seq=1 ttl=128
time=14 ms
28 bytes from 192.168.1.86 to 192.168.1.87: icmp_seq=2 ttl=128
time=13 ms
28 bytes from 192.168.1.86 to 192.168.1.87: icmp_seq=3 ttl=128
time=14 ms
uart:~$
```

If the private firewall is on the ping will fail.

```
uart:~$ net ping 192.168.1.86
PING 192.168.1.86
Ping timeout
uart:~$
```

The code in main relevant to the nRF7002 DK board is quite simple.

```
#ifdef CONFIG_NET_CONFIG_SETTINGS
/* With the code as written here
   DHCPv4 always starts on the Wi-Fi interface
   independent of the ordering.
*/
const struct device *dev = device_get_binding("wlan0");
```