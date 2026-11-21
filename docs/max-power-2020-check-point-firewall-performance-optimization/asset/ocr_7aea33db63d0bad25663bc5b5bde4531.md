There is still an easily-observed and clear delineation between the operating system of the firewall (Gaia kernel version 3.10 – based on Red Hat Enterprise Linux 7) and the actual Check Point firewall inspection code (INSPECT & SecureXL). This delineation is much less clear on solutions such as Cisco and Juniper which hide most of the internals of the OS from the end user. Fortunately Check Point does not hide its internals from its firewall administrators, and the full power of many Linux utilities and tools are available for our use which comes in quite handy. As such many of the techniques detailed in this book (especially in the early chapters) will be relevant on most generic Linux-based systems as well.

# Gaia 3.10 Kernel Update

Check Point version R80.30 provides the option to utilize the Red Hat Enterprise Linux (RHEL) version 7 release that ships with Gaia kernel 3.10, which is the replacement for the older RHEL5-based 2.6.18 kernel used by Gaia for almost 10 years. It is expected that future versions of Check Point firewall code will require the use of the new 3.10 kernel; Security Management Server (SMS) and Multi-Domain Servers (MDS) have already been utilizing the 3.10 kernel by default since version R80.20. This book will only cover Gaia kernel 3.10, and while many of the commands presented will probably work on the older 2.6.18 kernel, the output and interpretation of the results will be slightly different.

# Tip: Making Gaia Kernel Variable Adjustments

Many SecureKnowledge articles recommend modifying various kernel variables from their default values in order to rectify a functionality or other type of issue on a firewall. The typical files that might are modified are:

+   - $FWDIR/boot/modules/fwkern.conf
+   - $FWDIR/boot/modules/vpnkern.conf
+   - $PPKDIR/boot/modules/simkern.conf