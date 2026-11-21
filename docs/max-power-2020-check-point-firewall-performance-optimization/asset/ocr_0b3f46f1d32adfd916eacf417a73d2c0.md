SNQ/IRQ cores as well based on the change! Unfortunately this screen may not be available on all firewall models; your firewall must have at least six cores *and* must have at least one interface that supports Multi-Queue for this screen to be present. If this Gaia web page is not present on your firewall, just use `cpconfig` instead.

# RX-DRP Revisited: Still Racking Them Up?

Hopefully by now you have adjusted the number of Firewall Workers via `cpconfig` (almost certainly creating more SND/IRQ cores in the process), and there are now plenty of CPU resources to service SoflIRQs from the various NICs via Multi-Queue. You may have even already reached our goal of at least 50% idle on all cores during the firewall's busiest period.

Suppose that all SND/IRQ cores now stay well above 50% idle at all times on your firewall. But you make a disturbing discovery: the RX-DRP counter is still incrementing on one or more interfaces! Even more shocking, the RX-DRP counters seem to be constantly incrementing regardless of the time of day, or utilization level of the firewall and surrounding network! Examining the output of `ethtool -S` for the interface in question does not show any misses, buffering problems or any other kind of error conditions whatsoever. How can this be?

Earlier in the “RX-DRP Analysis & Discussion” section of this chapter we defined an RX-DRP as:

> The RX-DRP counter is incremented when the NIC driver is *unable* or *unwilling* to place a descriptor in the RX ring buffer pointing to the frame it just received from the NIC's hardware buffer.

We covered the “unable” part of the equation pretty thoroughly earlier in this chapter; a full RX ring buffer not getting emptied fast enough by SoftIRQ processing. Now it is time to talk about the “unwilling” part. Recall Stage 3 from “A Millisecond in the life of a frame”: