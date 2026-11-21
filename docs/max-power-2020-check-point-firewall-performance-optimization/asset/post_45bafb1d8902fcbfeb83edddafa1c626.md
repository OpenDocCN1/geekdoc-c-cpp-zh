
**rad_admin stats on (urlf|appi|malware|av)**
Enable rad daemon ThreatCloud interaction statistics
Page: 410

**sadf**
Export sar data into XML or database format
Page: 463

**sar**
System Activity Reporter – view Gaia OS statistics
Pages: 139, 141, 459, 459, 461, 467

**sar -A**
View all sar statistics
Pages: 460, 468

**sar -f /var/log/sa/sa19 -s 13:30:00 -P ALL**
View historical sar data
Pages: 461, 468

**sar -n EDEV**
View historical extended network interface statistics including errors/drops/overruns
Pages: 139, 179, 468

**sar -P ALL**
View individual core utilization
Pages: 140, 461, 468

**sar -u**
Show summarized CPU utilization
Page: 52

/sbin/cpuinfo
Display SMT/Hyperthreading state
Pages: 175, 222, 240

set interface ethX rx-ringsize X
Set interface RX ring size (clish)
Pages: 199, 200

show route
Show Gaia routing table (clish)
Page: 92

show routed cluster-state detailed
Display ClusterXL failover timeline (clish)
Pages: 156, 470

show route summary
Show source of routes in routing table (clish)
Page: 91

sim affinity -a
Set SecureXL to manage interface affinity
Page: 222

sim affinity -s
Set manual interface affinity via SecureXL
Page: 222

strace
Trace process system call execution (not included with Gaia OS)
Page: 121

**tc -s qdisc show**
Verify current FIFO queuing strategy for all interfaces
Page: 182

**tcptraceroute**
Send TCP-based traceroute for testing routing and policies in lieu of **ping**
Pages: 325, 326

**top**
Monitor Gaia processes, memory, and CPU utilization in real-time
Pages: 117, 120, 121, 124, 141, 143, 174

**top -b -d 5 -n 720 > outputfile**
Run top command in batch mode
Page: 143

**tracepath**
Determine minimum MTU in a network path
Page: 339

**traceroute**
Trace network path
Page: 44

**uptime**
Check Gaia system uptime
Pages: 48, 118, 180, 330

**vpn accel**
Enable/Disable SecureXL IPSec VPN acceleration
Pages: 343, 344, 345

## vpn show_tcpt

Show VPN users using the performance-impacting “Visitor Mode” enhancement
Page: 397

## vpn tu mstats

Monitor tunnel statistics for multicore IPSec VPN (R80.10+)
Page: 330

## vpn tu tlist

Monitor tunnel statistics for multicore IPSec VPN (R80.10+)
Page: 330

## watch -d netstat -ni

Monitor status of network counters
Page: 209

## Useful tcpdump Filters

tcpdump -vn -s 1500 -i (interface) 'ether[20:2] == 0x200'
Capture Cisco Discovery Protocol (CDP) packets with decode
Page: 45

tcpdump -vn -s 1500 -i (interface) ether proto 0x88cc
Capture Link Layer Discovery Protocol (LLDP) packets with decode
Page: 47

tcpdump -eni (interface) icmp and not icmp[0]=0 \
and not icmp[0]=8
Capture all ICMP packets not associated with ping testing traffic
Page: 106

tcpdump -eni any '((ip[6:2] > 0) and (not ip[6] = 64))'
OR
tcpdump -eni any "ip[6:2] & 0x1fff!=0"
Capture IP fragments only, show MAC addresses
Page: 250

tcpdump -c100 -eni (interface) not ether proto 0x0800 \
and not ether proto 0x0806
Capture non-IPv4 packets only
Page: 210

tcpdump -c 100 -eni (interface) not vlan
Capture untagged/native traffic only
Page: 212

tcpdump -vvv -ni (interface) stp
Capture switch BPDU frames
Page: 86

tcpdump -c100 -eni (interface) vlan
Capture only 802.1q-tagged traffic
Page: 211

tcpdump -c 100 -eni (interface) vlan and not \
" (ether[14:2] & 0x0fff = 4 or ether[14:2] & 0x0fff = 8 \
or ether[14:2] & 0x0fff = 96 )"
Capture traffic not tagged with known VLANs 4, 8, or 96
Page: 211

## Network Commands – Cisco IOS

- **no lldp transmit**
  Disable transmission of LLDP traffic on Cisco
  Page: 63

- **no lldp receive**
  Disable reception of LLDP traffic on Cisco
  Page: 63

- **service unsupported-transceiver**
  Permit operation with some Mellanox-based NICs
  Page: 63

- **set spantree portfast**
  Set Cisco switchport for portfast operation
  Page: 88

- **show buffers**
  Show Cisco buffering statistics including misses
  Pages: 48, 180

- **show cdp neighbors**
  Show adjacent Cisco devices via Cisco Discovery Protocol
  Page: 47

- **show interface**
  Show Cisco interface counters
  Page: 48

- **show lldp neighbors**
  Show adjacent devices via Link Layer Discovery Protocol
  Page: 47

- **show proc cpu**
  Show Cisco CPU utilization
  Page: 48

- **show proc mem**
  Show Cisco memory utilization
  Page: 48

- **show run interface (interface)**
  Show interface information including portfast state (Cisco)
  Page: 88

- **show spanning-tree detail**
  Show Cisco STP state – detailed
  Page: 87

- **show spanning-tree summary**
  Show Cisco STP state – summary
  Page: 87

- **show version**
  Display Cisco general information including uptime
  Pages: 48, 69

- **spanning-tree portfast**
  Enable STP portfast mode on a switchport (Cisco)
  Page: 88

![](img/5214c9d373b0b50ce0e82c177e1d30e2_514_0.png)

## Timothy C. Hall, CISSP

Mr. Hall has been performing Cybersecurity work for over 20 years and has worked with Check Point products since 1997. As a perennial top contributor to the CheckMates User Community with over 1,400 posts, Mr. Hall frequently lends his expertise to solving problems posted by Check Point users all over the world.

Typical causes of performance-related issues on Check Point (R) firewalls are explored in this book through a process of discovery, analysis, and remediation. This Third Edition has been fully updated for version R80.30 and Gaia kernel 3.10, and you will learn about:

- ~ Common OSI Layer 1-3 Performance Issues
- ~ Gaia OS Optimization
- ~ ClusterXL Health Assessment
- ~ CoreXL & SecureXL Tuning
- ~ Access Control Policy Optimization
- ~ IPsec VPN Performance Enhancement
- ~ Threat Prevention Policy Optimization
- ~ Active Streaming & HTTPS Inspection
- ~ Elephant Flows/Heavy Connections
- ~ Diagnosing Intermittent Performance Issues
- ~ Setting Up Proactive Performance-related Alerting
