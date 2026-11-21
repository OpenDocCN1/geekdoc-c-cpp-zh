![](bbox=[0.212, 0.106, 0.862, 0.413])

# Figure 5-51: Firewall Cluster Load Sharing Options

But in a strange twist, official support for both modes of ClusterXL Load Sharing was actually withdrawn in the initial R80.20 and R80.30 releases! At press time, support for ClusterXL Load Sharing had just been reintroduced to the R80.20 and R80.30 releases via Jumbo HFAs (takes 117+ and 76+, respectively), but still does not support VPNs. For the latest on the official status of ClusterXL Load Sharing see: sk162637: ClusterXL Load Sharing mode in R80.20 and above.

Can migrating to a Load Sharing model increase overall firewall performance? Yes. Is it worth the additional complexity and troubleshooting murkiness? For most sites in the real world the answer is a resounding NO. “But wait aren’t two heads better than one?” you ask. Your manager might also ask: “Why should our very expensive standby firewall just sit there and do nothing?”

To answer these questions let’s examine the two supported modes of ClusterXL Load Sharing:

+   1. Load Sharing Multicast – This active/active clustering mode leverages multicast MAC addresses for efficient traffic distribution to all members of the firewall cluster. While it is the most efficient Load Sharing method and can definitely boost overall cluster performance and throughput, it relies on multicast MAC