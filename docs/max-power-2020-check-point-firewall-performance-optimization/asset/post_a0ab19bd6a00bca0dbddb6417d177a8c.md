
SND/IRQ cores as well based on the change! Unfortunately this screen may not be available on all firewall models; your firewall must have at least six cores *and* must have at least one interface that supports Multi-Queue for this screen to be present. If this Gaia web page is not present on your firewall, just use `cpconfig` instead.

## RX-DRP Revisited: Still Racking Them Up?

Hopefully by now you have adjusted the number of Firewall Workers via `cpconfig` (almost certainly creating more SND/IRQ cores in the process), and there are now plenty of CPU resources to service SoftIRQs from the various NICs via Multi-Queue. You may have even already reached our goal of at least 50% idle on all cores during the firewall's busiest period.

Suppose that all SND/IRQ cores now stay well above 50% idle at all times on your firewall. But you make a disturbing discovery: the RX-DRP counter is still incrementing on one or more interfaces! Even more shocking, the RX-DRP counters seem to be constantly incrementing regardless of the time of day, or utilization level of the firewall and surrounding network! Examining the output of `ethtool -S` for the interface in question does not show any misses, buffering problems or any other kind of error conditions whatsoever. How can this be?

Earlier in the “RX-DRP Analysis & Discussion” section of this chapter we defined an RX-DRP as:

> The RX-DRP counter is incremented when the NIC driver is *unable* or *unwilling* to place a descriptor in the RX ring buffer pointing to the frame it just received from the NIC's hardware buffer.

We covered the “unable” part of the equation pretty thoroughly earlier in this chapter; a full RX ring buffer not getting emptied fast enough by SoftIRQ processing. Now it is time to talk about the “unwilling” part. Recall Stage 3 from “A Millisecond in the life of a frame”:

Stage 3: The NIC kernel driver begins processing the hardware interrupt, retrieves the frame from the NIC’s hardware buffer, and does various sanity checks on the frame. If the frame checks out, it places the frame into a reserved area in the host’s RAM memory called a “receive socket buffer”.

You are probably suspecting that the so-called “sanity check” on the frame failed for some reason, the frame was dropped, and RX-DRP got incremented as a result. Exactly what constitutes a “sanity check” in this context? You might guess that the frame itself was corrupt with a CRC or framing error, but no! That situation is reflected in the RX-ERR counter discussed in Chapter 2, not RX-DRP. There are two main causes for a frame sanity check failure leading to an RX-DRP: a frame was received carrying an unknown or undesired protocol type, or VLAN-tagged traffic is being received from the network in an inappropriate manner. Let’s examine each of these in detail, and how we can determine if these situations are present in your network.

## RX-DRP Culprit 1: Unknown or Undesired Protocol Type

In every Ethernet frame is a header field called “EtherType”. This field specifies the OSI Layer 3 protocol that the Ethernet frame is carrying. A very common value for this header field is 0x0800, which indicates that the frame is carrying an Internet Protocol version 4 (IPv4) packet. Look at this excerpt from Stage 6 of “A Millisecond in the life of a frame”:

Stage 6: At a later time the CPU begins SoftIRQ processing and looks in the ring buffer. If a descriptor is present, the CPU retrieves the frame from the associated receive socket buffer, clears the descriptor referencing the frame in the ring buffer, and sends the frame to all “registered receivers” which will be the SecureXL acceleration driver. If a tcpdump capture is currently running, libpcap will also be a “registered receiver” in that case and get a copy of the frame as well. The SoftIRQ processing continues until all ring buffers are completely emptied, or various packet count or time limits have been reached.

During hardware interrupt processing, the NIC driver will examine the EtherType field and verify there is a "registered receiver" present for the protocol specified in the frame header. If there is not, the frame is discarded and RX-DRP is incremented.

Example: an Ethernet frame arrives with an EtherType of 0x86dd indicating the presence of IPv6 in the Ethernet frame. If IPv6 has not been enabled on the firewall (it is off by default), the frame will be discarded by the NIC driver and RX-DRP incremented. What other protocols are known to cause this effect in the real world? Let's take a look at a brief sampling of other possible rogue EtherTypes you may see, that is by no means complete:

- Appletalk (0x809b)
- IPX (0x8137 or 0x8138)
- Ethernet Flow Control (0x8808) if NIC flow control is disabled
- Jumbo Frames (0x8870) if the firewall is not configured to process jumbo frames

The dropping of these protocols for which there is no "registered receiver" does cause a very small amount of overhead on the firewall during hardware interrupt processing, but unless the number of frames discarded in this way exceeds 0.1% of all inbound packets, you probably shouldn't worry too much about it. An easy way to confirm that the lack of a registered receiver is the cause of RX-DRPs is to perform the following test:

- 1. In a SSH or terminal window, run `watch -d netstat -ni` and confirm the constant incrementing of RX-DRP (on interface).
- 2. In a second SSH session, run `tcpdump -ni (interface) host 1.1.1.1`

Does the near constant incrementing of RX-DRP on that interface suddenly stop as long as the `tcpdump` is still running, and resume when the `tcpdump` is stopped? If so, the lack of a registered receiver is indeed the cause of the RX-DRPs. The specified filter expression (host 1.1.1.1 in our example) does not actually matter, since libpcap will register to receive all protocols on behalf of the running tcpdump, and then filter the packets based on the provided tcpdump expression. So long as the tcpdump is running, there is essentially a registered receiver for everything.

But how can we find out what these rogue protocols are, and more importantly figure out where they are coming from? Run this tcpdump command to show every frame not carrying IPv4 traffic or ARP traffic based on the EtherType header field:

```
tcpdump -c100 -eni (iface) not ether proto 0x0800 \
and not ether proto 0x0806 and not stp
```

(Note the '\' at the end of line 1 of this command is a backslash and allows us to continue the same command on a new line)

## RX-DRP Culprit 2: Unexpected or Invalid VLAN Tags

The following three situations can also cause RX-DRP to increment on an interface:

- 1. The firewall's interface is not configured for 802.1q VLAN tagging (it is just using a directly assigned IP address with no subinterfaces), yet is receiving VLAN-tagged frames from the switch. Any tagged frames will be discarded and RX-DRP incremented.
- 2. The firewall's interface is configured for 802.1q VLAN tagging via subinterfaces for a quantity of known VLAN tags; however it is also receiving tagged traffic referencing an unknown VLAN tag. These frames will be discarded and RX-DRP incremented.
- 3. The firewall's interface is configured for 802.1q VLAN tagging via subinterfaces for a quantity of known VLAN tags, however it is also receiving untagged traffic (possibly from the “native” VLAN) and the leading/untagged physical firewall interface has no IP address configuration set. These untagged frames will be discarded and RX-DRP incremented.

Needless to say these situations indicate a misconfigured network; VLAN traffic is not being properly pruned by the switch attached to the firewall. Using various invocations of tcpdump we can determine the EtherType of invalid frames that are present and where they are coming from.

If you suspect Situation #1 is present, run:

```
tcpdump -c100 -eni (iface) vlan
```

This will display all VLAN-tagged frames (which shouldn't be arriving in the first place), along with the source MAC address of the device that sent them to the firewall.

If you suspect Situation #2 is present, the tcpdump syntax is a little more complicated, due to a quirk with how tcpdump handles multiple vlan expressions. First off you need to determine the list of VLAN tags that the firewall is properly configured to receive on the problematic interface. This can easily be accomplished with the ifconfig -a command, or from the Gaia web interface. Let's suppose the valid VLAN tags for an interface are determined to be 4, 8, and 96. To view all other possible VLAN tags arriving inappropriately, you'd think this command would do the trick:

```
tcpdump -c 100 -eni (iface) vlan and not vlan 4 \
and not vlan 8 and not vlan 96
```

(Note the '\' at the end of line 1 of this command is a backslash and allows us to continue the same command on a new line)

This will not work the way you expect due to the above-referenced quirk in how tcpdump handles multiple vlan expressions. The following however will work and show us traffic associated with all VLAN tags, except the known valid ones (4, 8 and 96 in our example):

```
tcpdump -c 100 -eni (iface) vlan and not \
"(ether[14:2]&0x0fff = 4 or ether[14:2]&0x0fff = 8 \
or ether[14:2]&0x0fff = 96)"
```
