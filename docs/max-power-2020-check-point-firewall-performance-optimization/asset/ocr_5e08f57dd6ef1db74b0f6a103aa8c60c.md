![](bbox=[0.13, 0.1, 0.93, 0.64])

Figure 9-125: A Very Bad VPN Setup

While the above VPN Community object configuration is certainly not typical, it has been deliberately exaggerated for dramatic effect. With any significant amount of traffic and large number of individual communicating IP addresses utilizing this VPN, CPU load on the firewall will be astronomical, and performance for the entire firewall will be severely degraded.

Notice the abnormally low (but perfectly legal) Security Association (SA) Lifetimes for Phase 1 and Phase 2, PFS is enabled, and VPN tunnel sharing is set to “One VPN tunnel per each pair of hosts”. Suppose that with this configuration, 100 unique hosts on