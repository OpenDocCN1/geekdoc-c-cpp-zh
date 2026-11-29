# 3-4-2 µC/TCP-IP AND µC/DHCPc

µC/TCP-IP and µC/DHCPc are provided in linkable library format mostly to allow µC/Probe (see Appendix C, “µC/Probe” on page 869) to run using an Ethernet connection. The libraries have been compiled with speed and size optimization but also have limitations as listed below. However, µC/TCP-IP licensees will obtain the full source code for µC/TCP-IP and thus all these restrictions can easily be lifted.

+   - µC/TCP-IP only supports one interface with one configured IP address
+   - Loopback mode has been disabled
+   - The ARP cache only contains three entries
+   - Allow up to ten sockets
+   - select() API disabled

The µC/DHCPc library provides full functionality and thus allows clients to obtain an IP address from a DHCP server or an IP address when connected directly to a PC (this is called “AutoIP” or Link-Local address assignment).

# 3-5 RENESAS SIGNAL PROCESSING LIBRARY (SPL)

The Renesas Signal Processing Library (SPL) is a set of routines that implement filter functions and signal processing primitives. The SPL has been optimized for performance in RX600 core based processors. This library is available free of charge to users of Renesas RX600 based MCU devices. It is distributed in object form and users are required to agree to a click-through license. The SPL implements some of the most frequently used functions in typical signal processing applications such as speech processing, digital filters, image processing to name a few. The library is accompanied by a user manual and sample workspace.