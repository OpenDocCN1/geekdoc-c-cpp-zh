
```
C:\>pathping -n 4.2.2.2

Tracing route to 4.2.2.2 over a maximum of 30 hops

  0  10.30.11.222
  1  10.30.11.254
  2  10.30.11.254
  3  205.214.4.1
  4  205.214.4.53
  5  *    4.53.14.89
  6  *    4.69.145.139
  7  4.2.2.2

Computing statistics for 175 seconds...
              Source to Here   This Node/Link
Hop  RTT    Lost/Sent = Pct  Lost/Sent = Pct  Address
  0  0ms     0/ 100 =  0%     0/ 100 =  0%  10.30.11.222
                                 0/ 100 =  0%
  1  0ms     0/ 100 =  0%     0/ 100 =  0%  10.30.11.254
                                 0/ 100 =  0%
  2  0ms     0/ 100 =  0%     0/ 100 =  0%  10.30.11.254
                                 0/ 100 =  0%
  3  0ms     0/ 100 =  0%     0/ 100 =  0%  205.214.4.1
                                 0/ 100 =  0%
  4  0ms     0/ 100 =  0%     0/ 100 =  0%  205.214.65.5
                                 0/ 100 =  0%
  5  28ms    0/ 100 =  0%     0/ 100 =  0%  4.53.14.89
                                 0/ 100 =  0%
  6  ---   100/ 100 =100%  100/ 100 =100%  4.69.145.139
                                 0/ 100 =  0%
  7  15ms    0/ 100 =  0%     0/ 100 =  0%  4.2.2.2

Trace complete.
```

### Figure 1-5: Windows pathping Command Example

If the firewall hop shows up as stars (** *) in the traceroute/pathping output, it would be helpful to permit service “Any” from your testing workstation IP address to the firewall object itself in the security policy. This rule will need to be one of the first rules in your rulebase, and placed prior to the firewall stealth rule. Using the netstat -rn command (which works on both Gaia and Windows) can also help determine the routing path.

Determining the Layer 2 switching path is a little more difficult and may involve tracing cables. If you are using Cisco switches in your network, from the firewall you can sniff and decode Cisco Discovery Protocol (CDP) frames from the switch attached to the firewall with this command:

```
tcpdump -vn -s 1500 -i (interface) 'ether[20:2] == 0x2000'
```

```
# tcpdump -vn -s 1500 -i Mgmt 'ether[20:2] == 0x2000'
03:57:11.920646 CDPv2, ttl: 180s, checksum: 692 (unverified), length
Device-ID (0x01), length: 7 bytes: 'Switch0'
Version String (0x05), length: 189 bytes:
Cisco IOS Software, C3550 Software (C3550-IPSERVICESK9-M),
Version 12.2(44)SE6, RELEASE SOFTWARE (fc1)
Copyright (c) 1986-2009 by Cisco Systems, Inc.
Compiled Mon 09-Mar-09 20:28 by gerendy
Platform (0x06), length: 17 bytes: 'Cisco WS-C3550-48'
Address (0x02), length: 13 bytes: IPv4 (1) 10.30.11.200
Port-ID (0x03), length: 16 bytes: 'FastEthernet0/10'
Capability (0x04), length: 4 bytes: (0x00000029) Router,
L2 Switch, IGMP snooping
Protocol-Hello option (0x08), length: 32 bytes:
VTP Management Domain (0x09), length: 14 bytes: 'shadowpeak.com'
Native VLAN ID (0x0a), length: 2 bytes: 11
Duplex (0x0b), length: 1 byte: full
AVVID trust bitmap (0x12), length: 1 byte: 0x00
AVVID untrusted ports CoS (0x13), length: 1 byte: 0x00
Management Addresses (0x16), length: 13 bytes:
IPv4 (1) 10.30.11.200
```

### Figure 1-6: tcpdump Decode of CDP Traffic

From your testing workstation, you can do something similar in Wireshark. Start a capture on your network interface and use the following filter:

```
eth.dst == 01:00:0c:cc:cc:cc
```

![](img/5214c9d373b0b50ce0e82c177e1d30e2_47_0.png)

### Figure 1-7: Wireshark Decode of CDP Traffic

The CDP traffic should tell you enough about the locally attached switch to identify it. Keep in mind that there may be many other switches in the path between your testing workstation and the firewall depending upon the architecture of your network; you need to discover them all. If they are Cisco switches and you can obtain command-line access to them, running the Cisco IOS command show cdp neighbors is helpful for identifying adjacent switches.

Depending on the vendor (and version) of the networking devices used in your environment, they may be using the IEEE 802.1AB Link Layer Discovery Protocol (LLDP) instead of CDP. The Cisco command show lldp neighbors is helpful for identifying adjacent switches; use this command to view and decode LLDP traffic:

```
tcpdump -vn -s 1500 -i (interface) ether proto 0x88cc
```

Make a quick diagram of all the devices in your testing path for future reference as you will need it later. It doesn't need to be elaborate or pretty.

## Network Device Health Check

Now that you have discovered all the intervening devices in your network test path (which can include routers, switches, other vendor’s firewalls as well as in-line appliances such as IPS & Web filters) it is time to assess their health. The procedure to do this will vary depending on the vendor involved, but more often than not the intervening devices will be some kind of Cisco device, or something that is running a variant of the Linux OS. Specific commands for these two common devices will be included; if you don’t have administrative access to these devices you may need to ask someone on your network team to run them for you. When assessing the health of a network device, there are five basic things you should look at:

- CPU Load (Cisco: show proc cpu; Linux: top, sar)
- Free Memory or lack thereof (Cisco: show proc mem; Linux: free -m, top)
- Network Interface Errors such as CRC/framing errors and interface crashes or resets. Don't forget to check both the ingress interface for network traffic (which is the one that will show up in a traceroute/tracert) and the egress interface. (Cisco: show interface and look at “input error”, “output error”, and “carrier transitions” counters; Linux: netstat -ni and look for RX-ERR/RX-OVR; ifconfig (interface) and check “carrier” value)
- Network Buffer Processing Errors - Don't forget to check both the ingress interface for network traffic (which is the one that will show up in a traceroute/tracert) and the egress interface. (Cisco: show buffers and look for misses; Linux: netstat -ni and look for RX-DRP)
- Device Uptime in case the device is unstable or crashing constantly (Cisco: show version; Linux: uptime)

Any devices with nonzero error counters (especially if they are actively incrementing), experiencing CPU load at a perpetually high utilization value, that are unusually low on free memory, or with a suspiciously short uptime should be investigated and hopefully corrected before you begin your tuning efforts on the firewall. You may have just found your main network performance problem and for once the firewall was not completely to blame! Amazing!

## Monitoring Blade Present?

Do you have the Monitoring Blade (CPSB-MNTR) as part of your Security Management Server (SMS) or Multi-Domain Server (MDS) license? These days almost all new SMS and MDS licensing bundles include the Monitoring Blade license, but some older bundles may not. The easiest way to tell is by starting the SmartView Monitor GUI application. To do this from the SmartConsole, select the “Tunnel & User Monitoring” link from the R80+ SmartConsole as shown here:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_50_0.png)

### Figure 1-8: Invoking SmartView Monitor from the R80+ SmartConsole

Now look at the categories displayed by the SmartView Monitor:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_51_0.png)

### Monitoring Blade

### No Monitoring Blade

### Figure 1-9: Monitoring Blade Additional Reports

If a Monitoring Blade license is present, the SmartConsole can directly provide the same Traffic/System Counters functionality as the SmartView Monitor, by right-clicking a firewall object on the “Gateways and Servers” tab and selecting “Monitor”. A command-line alternative for any missing functions of the SmartView Monitor will be provided where needed, but it is far more convenient to access this data graphically in the SmartConsole or SmartView Monitor. Another option is to contact your Check Point reseller and request a 30-day evaluation license that will enable the enhanced SmartView Monitor reports. Once the evaluation license is properly attached the full reporting capabilities of the SmartView Monitor will be available to you. If you have some leftover year-end money in your budget my first recommendation is always to purchase the Monitoring Blade if you don’t already have it, as its graphing capabilities make performance troubleshooting much easier.
