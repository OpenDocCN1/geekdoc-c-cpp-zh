Create five Node...Host objects that look like this:
OutsideBC: 129.82.102.255
DMZBC: 10.1.1.255
DMZ2BC: 192.168.1.255
InternalBC: 172.16.255.255
AllOnesBC: 255.255.255.255

Put all five Host objects in a Group called “Broadcast_Nets”. Now create an early rule like this prior to the firewall’s Stealth Rule:

| No. | Hits | Source | Destination | VPN | Services & Action | Track |
|---|---|---|---|---|---|---|
| 1 | | * Any | Broadcast_Nets | * Any | * Any Drop | None |
Figure 8-108: Broadcast Logging Suppression Policy Rule

Now all broadcast IP traffic that wouldn’t be allowed to cross the firewall anyway will be silently discarded. Layer 2 MAC address broadcasts to ff:ff:ff:ff:ff:ff and multicast MAC addresses will still work, so protocols such as ARP and VRRP will be unaffected by this rule.

+   4. Clean up garbage internal traffic. While examining logs create a source filter matching only packets sourced from your internal network and DMZ(s). Add another filter in the Action column to only show Drop and Reject actions. Do you see internal systems constantly trying to connect somewhere using prohibited protocols (like NTP, DNS, NNTP, SNMP, and POP3/IMAP) that are being blocked by your security policy? Contact the administrators of those systems and tell them to either turn these features off, or modify them so they stop constantly trying to reach these prohibited services through the firewall. Typically there are a handful of very bad offenders in this area, and once they clean up their act a surprising amount of policy evaluation and logging overhead can be saved on the firewall. If they refuse to clean up their act, or forcing them to do so would spark an OSI Layer 8 issue (company policies firestorm), check out the Rate Limiting