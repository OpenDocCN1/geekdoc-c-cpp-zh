will incur a roughly 20% performance penalty but open up some other interesting functionality options described below. On firewalls that have 32 or less cores present (whether it is 32 physical cores or 16 cores with SMT/Hyperthreading enabled), USFW should be disabled.

If there are 32 or less cores present and USFW is Enabled on your firewall, I'd recommend engaging with the Check Point TAC to determine why USFW is enabled before attempting to disable it, as TAC can examine your particular configuration and make a good recommendation. See here for updates: sk149973: How to enable USFW (User-Space Firewall) on a 23900 appliance.

Here is a summary of the USFW Pros and Cons for your consideration:

# USFW Enabled Pros:

+   - Able to utilize more than 40 cores
+   - Number of Firewall Workers/Instances can be adjusted from cpconfig “on the fly” without a reboot. See sk160872: How to execute CoreXL changes on the fly without rebooting your system
+   - May increase the stability/reliability of the system, since a rare fatal error and crash in a fwk* process will not also panic the entire Gaia kernel as well; the crashed fwk* process can just be respawed by fwk_forker
+   - Potentially much more kernel memory available for tracking millions or tens of millions of connections in the kernel-based state table

# USFW Enabled Cons:

+   - 20% performance penalty due to kernel→process space transitions for all non-accelerated traffic
+   - Priority Queues feature can only be used in static mode; real-time loads cannot be used to reduce priority of elephant/heavy flows. Eviluator-only detection of elephant/heavy flows is also not supported if USFW is enabled. See Chapter 12 for more information about these USFW-related limitations in dealing with elephant flows.