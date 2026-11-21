
```
example would be: fw up_execute src=129.82.102.32 dst=2.3.2.2
dport=21 ipp=6
```

While Packet Mode searches and fw up_execute can tell you exactly how a policy will be applied, it cannot tell you how Gaia will route traffic associated with that connection. Even if your policy permits a certain connection, if the routing configured in Gaia is not correct the connection will fail. To test routing use the ip route get command from expert mode on the firewall like this:

```
[Expert@fw:0]# ip route get 129.82.102.32
129.82.102.32 via 172.31.128.1 dev eth1 src 172.31.128.251
cache mtu 1500 advmss 1460 hoplimit 64
[Expert@fw:0]#
```

### Figure 8-123: Testing the Gaia Routing Table with ip route get

Another prior technique for testing policies was using the packet injector tool pinj to craft the exact traffic you want to test (complete with IP addresses and port numbers), then inject it into the firewall and watch what happens. Once successfully injected, the packet is treated like any other packet that arrived at the firewall and will be evaluated against policies, create the usual log entries, and if accepted will go through all four firewall processing points (i/oO). Very handy when you don't have access to the systems involved to launch test traffic, yet still want to see whether the firewall will handle certain traffic the way you expect. By using the pinj tool, not only will you be able to see if the packet was allowed by the firewall, but also exactly how Gaia routed it. Unfortunately at press time the pinj tool was only supported for R80.10 and earlier firewalls, and it does not work on R80.20+ at all. See here for the latest updates: sk110865: Check Point Packet Injector.

One other tool that can be used if pinj is unavailable is tcptraceroute; for our example we would invoke it as follows: tcptraceroute -4 -T -p 21 2.3.2.2:

```
[Expert@fw:0]# tcptraceroute -4 -T -p 21 2.3.2.2
traceroute to 2.3.2.2 (2.3.2.2), 30 hops max, 40 byte packets
1 172.31.128.1 (172.31.128.1) 1.329 ms 1.453 ms 1.286 ms
2 172.31.128.1 (172.31.128.1) 2.017 ms 0.989 ms 1.556 ms
3 96.120.12.57 (96.120.12.57) 22.844 ms 24.485 ms 21.832
4 ae-27-ar01.denver.co.denver.comcast.net (68.86.128.5) 24
```

### Figure 8-124: tcptraceroute Example Usage

Note that traffic injected on the firewall itself with the tcptraceroute tool will only pass through the outbound INSPECT driver processing points (oO), and skip the inbound processing points (iI). Also note that an arbitrary source IP address (such as 192.82.102.32) cannot be specified with the -s option.

## Access Control Policy Tuning: Key Points

- Properly defining your firewall's interface topology is crucial to proper application of the “Internet” network object and any Security Zone objects that are in use, and not running afoul of antispoofing enforcement.
- Geo Policy & GEO Updatable objects can be used to drop large amounts of undesirable network traffic with minimal processing overhead, based on a source or destination geographic country.
- From a firewall performance tuning perspective, there are minimal differences between utilizing Ordered vs. Unified/Inline layers in a security policy.
- Avoid the use of object “Any” in as many columns of your policy layers as possible, but especially the Destination column to help maximize the performance gains provided by Column-based Matching and Early Drop.
- Utilize object “Internet” in the Destination column of APCL/URLF policies and try to avoid using “Any”.
- Session Rate Acceleration uses Accept Templates to accelerate the start of a new connection, and avoid a computationally expensive security policy rule base lookup in the Network policy layer.
- Ensure that SecureXL Accept Templating is fully enabled to save rulebase lookup overhead in the F2X path on the Firewall Worker instances.
- NAT Templates are enabled by default and permit SecureXL templating of NATed connections, and are applied before the NAT lookup cache.
- A “many to fewer” manual Hide NAT rule can permit more than 50,000 concurrent connections to the same destination.
- Enhanced logging of TCP connections being idled out of the firewall's state table is available via TCP State Logging; specifying “Accounting” in the Track column of a rule provides additional routing statistics about the matched connection.
- Policy changes can be tested with Packet Mode searches and the fw up_execute command.

## CHAPTER 9

## SITE-TO-SITE VPN OPTIMIZATION

> There are two types of cryptography in this world: cryptography that will stop your kid sister from reading your files, and cryptography that will stop major governments from reading your files.
> 
> - Bruce Schneier

## Introduction & Discovery

There are a special set of considerations for Virtual Private Network (VPN) performance in the context of CoreXL and SecureXL. However if you do a substantial amount of work with site-to-site IPSec VPNs on Check Point firewalls, I cannot recommend strongly enough taking the time to read through the following SK in its entirety: sk104760: ATRG: VPN Core. A bit lengthy to be sure, and it only contains a few performance-oriented tidbits scattered throughout, but it is absolutely invaluable for obtaining a good understanding of how IPSec VPNs really work on a Check Point firewall. Also to view the latest VPN-related performance tips from Check Point, be sure to check out sk105119: Best Practices - VPN Performance.

## Make the Call: Where to Focus in this Chapter (or not)

If site-to-site VPNs are not in use on your firewall, the tuning concepts presented in this chapter will not apply and your time is probably better spent elsewhere. First off, run the enabled_blades command. If you don’t see phrase “vpn” in the output, the IPsec VPN is not even enabled on your firewall and this chapter is not relevant to you.

However even if “vpn” does show up in the output, that doesn’t mean that your firewall is actually participating in any site-to-site VPNs. To check this, run cpstat -f default vpn. If the values for encrypted and decrypted packets are zero, the firewall is not actively participating in any site-to-site VPNs; this assumes the firewall has been up and running for a reasonable amount of time since these counters are cleared by a reboot, so use the command uptime to verify the firewall has been running for at least a week or so.

## MultiCore IPsec VPN & Route-based VPNs

Starting in R80.10, IPsec VPN traffic is now balanced across all Firewall Worker instances by default on R80.10+ gateway, which resolved a longstanding single-core limitation in R77.30 and earlier. The commands vpn tu tlist and vpn tu mstats can be used to monitor the state of IPsec connections being balanced across the various Firewall Worker instances. While it is technically possible to switch off this MultiCore IPsec feature by setting the kernel variable enable_ipsec_multi_core to zero on R80.10+, doing so is not supported as explicitly stated here: sk118097: MultiCore Support for IPsec VPN in R80.10 and above.

R80.10+ firewalls also now support the use of route-based VPNs and CoreXL together. Rarely used in the real world due to a longstanding CoreXL limitation, route-based VPNs utilize VPN Tunnel Interfaces (VTIs) and IP routing to determine what candidate traffic is “interesting” in regards to a VPN tunnel and needs to be encrypted. The overwhelming majority of Check Point IPsec VPNs currently are “domain-based”, which means the VPN domain (formerly called “encryption domain”) settings on the topology of the VPN endpoints determine which candidate traffic is “interesting” and requires encryption.

CheckMates user Danny Jung has created an impressive “one-liner” tool to conveniently display the VPN domain of a gateway from the CLI; this tool can be accessed here: One-liner to show VPN topology on gateways.

Route-based VPNs provide incredible flexibility in utilizing dynamic routing protocols such as OSPF through VPN tunnels, exchanging routing information with remote VPN sites, and even being able to dynamically adapt to VPN failures by changing firewall routes to avoid congested or inoperable network links. There is one caveat to be aware of however; the QoS blade is still not supported if VTIs are in use on a firewall, see: sk34086: QoS support on Virtual Tunnel Interfaces (VTI). Note that this limitation only applies to the QoS blade, and not to Limit actions specified in an APCL/URLF policy layer.

## 3DES vs. AES & AES New Instructions (AES-NI)

Regardless of the code version you are utilizing on your firewall, the Advanced Encryption Standard (AES) algorithm is much more computationally efficient than Triple-DES (3DES). Converting existing tunnels from using 3DES to some form of AES can help significantly reduce CPU load, and also optimize any VPN processing that may be occurring on the SND/IRQ cores in the SecureXL Accelerated Path.

The 3DES algorithm was hurriedly introduced when it became clear that the 56-bit DES algorithm no longer provided a reasonable level of security. 3DES was originally designed to run directly on hardware, and performs poorly when virtualized in software on commodity processors such as Intel/AMD. The AES algorithm however was designed from the beginning to run efficiently on commodity processors, and tends to be at least 2-3 times faster than 3DES in the real world.

Another feature worth verifying is the Intel AES New Instructions (NI) processor extensions on your firewall, which can offload AES operations from the main CPU and into specialized hardware that is a part of recent Intel server-class processor architectures. Most Check Point firewall appliances sold today support AES-NI acceleration; generally speaking appliance model numbers 5600 and higher support AES-NI, except the 12200 model and the obsolete Power-1 9000/11000 series. The 3100 and 3200 firewall appliance models also support AES-NI.
