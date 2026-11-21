
![](img/5214c9d373b0b50ce0e82c177e1d30e2_318_0.png)

Figure 8-118: Session Timeout for TCP Services

- 3. Configure the firewall to send a TCP RST packet to both participants of a connection that has been idled out. Upon receipt of the TCP RST, both participants instantly realize their connection is gone and launch a new one immediately to recover from the situation. To enable this feature “on the fly”, the command is `fw ctl set int fw_rst_expired_conn 1`. This setting will not survive a reboot, so to make it permanent you’ll need to see the following for more details: sk19746: How to force a Security Gateway to send a TCP RST packet upon TCP connection expiration.

- 4. In some cases however #3 will not fully remediate the situation, and you will be forced to go one step further with this: `fw ctl set int fw_reject_non_syn 1`. A classic example of an application that requires this firewall setting is SAP HANA traffic. This setting also handles client port reuse out of state errors when RST packets from the server to the clients get lost (e.g. due to policy install or packet loss). Bear in mind however that this setting is quite likely to make your friendly auditor/penetration tester upset with you, since the firewall will now issue a TCP RST for all received packets that are out of state and have the ACK flag set. An auditor running a TCP ACK `nmap` scan will have it light up like a Christmas tree, with tens of thousands of ports showing up as filtered instead of closed. For this reason, using this setting is generally not recommended on an Internet perimeter firewall, but may be acceptable on some internal firewalls.

## Tracking Connection Timeouts

If you continue to have trouble with connections being idled out of the firewall's state table (and it is suspected the firewall is doing so inappropriately), you can configure the firewall to start creating extra log detail specifying when a connection was removed from the state table due to inactivity, and even whether it successfully established at all in the first place:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_320_0.png)

Figure 8-119: Enhanced TCP State Logging Example

Check out sk101221: TCP state logging. Configuring TCP State Logging can be performed directly on the firewall object from the SmartConsole as shown here:

- General Properties
- Cluster Members
- ClusterXL and VRRP
- Network Management
- NAT
- HTTPS Inspection
- HTTP/HTTPS Proxy
- Platform Portal
- IPSec VPN
- VPN Clients
- Logs
  - Local Storage
  - Additional Logging
- Policy
- Optimizations
- Hit Count
- Other

Log Forwarding Settings
Forward log files to Log Server:
Log forwarding schedule:
Log Files
Create a new log file when the current file is larger than: 1000
Create a new log file on scheduled times:
Advanced Settings
When disk space is below: 100 MBytes, stop logging.
Reset all connections when logs are not saved.
Update Account Log every 3600 Seconds
Turn on QoS Logging
Detect new Linux LXC application names
Include TCP state information: Never
Never
When connection closed ungracefully
When connection closed
When connection state change

Figure 8-120: Enabling TCP State Logging from the SmartConsole

This feature is useful for troubleshooting intermittently hung or timed out connections that degrade application performance. If you’d like to obtain more information about the live contents of the firewall’s connections table in a human readable format, including the current values of the connection idle timers, try the `fw ctl conntab` command:

```
[Expert@fw:0]# fw ctl conntab
<(outbound, src=[172.31.128.251,40870], dest=[8.8.8.8,53], UDP);
18/40 rule=0, service=domain-udp(333), Ifnsin=2, Ifnsout=2, conn modules: RTM2>
<(inbound, src=[192.0.2.222,1247], dest=[146.20.132.177,80], TCP);
3587/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366), Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1059], dest=[23.35.204.171,80], TCP);
3554/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366), Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1162], dest=[74.125.124.113,80], TCP);
3559/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366), Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1474], dest=[172.217.1.70,443], TCP);
3572/3600 rule=7, tcp state=TCP_ESTABLISHED, service=https(368), Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
```

Figure 8-121: Using fw ctl conntab to View Connection Idle Timers

## Logs: Accounting

An alternative to the TCP State Logging feature is using the “Account” option in the Track column of the rule matching the problematic traffic. When this option is set for a rule, an Accept entry is created at the start of the connection just as it is when the Track column is set to Log. However once the connection finishes (FIN, RST, idle time out, etc.) or every 10 minutes if the connection exists that long, the original log entry is converted from a “Log” type to an “Account” type. Additional information such as firewall routing egress interface, connection time, and number of bytes sent and received is added:

### Accept

ssh Traffic Accepted from 192.0.2.1 to 192.0.2.80

| Property | Value |
| :--- | :--- |
| Origin | R8030 |
| Time | Today, 9:20:38 AM |
| Blade | Firewall |
| Product Family | Access |
| Type | Connection |
| Source | 192.0.2.1 |
| Source Port | 51448 |
| Source Zone | Internal |
| Destination | R8030 (192.0.2.80) |
| Destination Zone | Local |
| Service | ssh (TCP/22) |
| Interface | eth0 |
| Connection Direction | Internal |

| Property | Value |
| :--- | :--- |
| Packets | 1327 |
| Start Time | Today, 9:20:37 AM |
| Elapsed | 00:00:19 |
| Bytes (sent/received) | 209.1 KB (0 B \ 192 KB) |
| Client Inbound Packets | 283 |
| Client Outbound Packets | 1044 |
| Server Inbound Packets | 0 |
| Server Outbound Packets | 0 |
| Client Inbound Bytes | 17.1 KB |
| Client Outbound Bytes | 192 KB |
| Server Inbound Bytes | 0 B |
| Server Outbound Bytes | 0 B |
| Client Inbound Interface | eth0 |
| Client Outbound Interface | eth0 |

Figure 8-122: Additional Statistics Provided by the “Accounting” Log Option

While the Accounting option can be used to infer connection and session behavior, new to R80.10+ management is a feature called “Session Logging”. When enabled, this feature will correlate multiple individual connections into a single “session” that has additional logging information provided. See the following thread at CheckMates called "Infinity R80.10 'Cool Feature of the Day' - Session logging" for more information about this great feature: Infinity R80.10 "Cool Feature of the Day" - Session logging.

## Your Final Connection-Tracking Option: conn_life_cycle.sh

If you still can't figure out why certain connections through the firewall seem to be spuriously failing, check out the sparsely-documented "Connection Life Cycle" debugging tool called conn_life_cycle.sh. Introduced in R80.20, it is used in coordination with kernel debugging to organize the kernel debug outputs from a connection-centric perspective, thus allowing the life-cycle of a connection to be easily observed. What little documentation exists for this great tool is located on page 266 of the R80.30 Performance Tuning Administration Guide.

## Testing Policies: Packet Mode Searches & fw up_execute

So you've spent a lot of time optimizing your policy layers and they are looking great. But a user calls you and asks a seemingly innocuous question: "If I try to go from system 129.82.102.32 to system 2.3.2.2 for service FTP, will the firewall allow it?" There are thousands of rules in your policy, how are you going to find whether there is a matching rule for this type of traffic? The user could just try it of course, but suppose they can't yet because they are waiting on the network team to install the needed network ports. The go-live for these new systems is 3:00AM Sunday morning, so the user will just call you then if it doesn't work and have you add a new firewall rule. Uh, no thanks! Let's find out right now and make the changes ahead of time if needed so we don't get woken up! There are two main ways to accomplish this: A Packet Mode search from the SmartConsole or the command fw up_execute.

For an example of how to conduct Packet Mode searches from the SmartConsole, consult the CheckMates article here: Packet Mode, a new way of searching through your security policy in R80.10. Note that the equivalent of packet mode searches can also be performed on a live firewall with the fw up_execute command which is documented in the R80.30 Command Line Interface (CLI) Reference Guide, the syntax for our
