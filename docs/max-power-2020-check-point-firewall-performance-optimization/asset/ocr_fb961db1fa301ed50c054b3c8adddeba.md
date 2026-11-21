![](bbox=[0.19, 0.1, 0.87, 0.47])

Figure 7-85: Inspection Settings IP Fragments Checkbox

> > One last time: be careful with this one! You can cause a huge outage by unchecking the box. Due to the SecureXL changes in R80.20+ doing this is highly unlikely to help much anyway!

# SecureXL Tables & Debugging

Suppose a certain connection traversing the firewall is experiencing a latency or functionality issue. It could well be one of those dreaded “legacy applications” that nobody wants to think about or interfere with, similar to the “Behemoth” system discussed earlier in the book. In the usual finger-pointing that ensues, the firewall will of course be blamed first, and must be cleared of any wrongdoing. You check the firewall logs and everything looks fine, with only Accept/Allow actions for the connection in question; no drops/blocks from APCL/URLF, IPS, Threat Prevention or any other blades are present. You have run a `tcpdump` or `fw monitor` and have verified basic