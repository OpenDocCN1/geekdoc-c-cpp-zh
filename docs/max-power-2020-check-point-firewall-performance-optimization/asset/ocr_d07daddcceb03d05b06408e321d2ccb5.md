During hardware interrupt processing, the NIC driver will examine the EtherType field and verify there is a "registered receiver" present for the protocol specified in the frame header. If there is not, the frame is discarded and RX-DRP is incremented.

Example: an Ethernet frame arrives with an EtherType of 0x86dd indicating the presence of IPv6 in the Ethernet frame. If IPv6 has not been enabled on the firewall (it is off by default), the frame will be discarded by the NIC driver and RX-DRP incremented. What other protocols are known to cause this effect in the real world? Let's take a look at a brief sampling of other possible rogue EtherTypes you may see, that is by no means complete:

+   - Appletalk (0x809b)
+   - IPX (0x8137 or 0x8138)
+   - Ethernet Flow Control (0x8808) if NIC flow control is disabled
+   - Jumbo Frames (0x8870) if the firewall is not configured to process jumbo frames

The dropping of these protocols for which there is no "registered receiver" does cause a very small amount of overhead on the firewall during hardware interrupt processing, but unless the number of frames discarded in this way exceeds 0.1% of all inbound packets, you probably shouldn't worry too much about it. An easy way to confirm that the lack of a registered receiver is the cause of RX-DRPs is to perform the following test:

+   1. In a SSH or terminal window, run `watch -d netstat -ni` and confirm the constant incrementing of RX-DRP (on interface).
+   2. In a second SSH session, run `tcpdump -ni (interface) host 1.1.1.1`

Does the near constant incrementing of RX-DRP on that interface suddenly stop as long as the `tcpdump` is still running, and resume when the `tcpdump` is stopped? If so, the lack of a registered receiver is indeed the cause of the RX-DRPs. The specified filter expression (host 1.1.1.1 in our example) does not actually matter, since libpcap will