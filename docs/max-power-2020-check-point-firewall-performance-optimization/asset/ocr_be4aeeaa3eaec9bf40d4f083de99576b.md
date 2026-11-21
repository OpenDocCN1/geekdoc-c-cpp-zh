is nothing more you need to do!
Those of you with extensive Check Point experience are probably thinking right now:
“Wait a minute that was way too easy, what am I missing here?” You aren’t missing
anything. The restrictions that would typically impact the proper formation of Accept
Templates were significantly relaxed starting in firewall version R80.10. As such the
chances of Accept Templating getting stopped somewhere and tuning adjustments being
required have been substantially reduced.
But what if you see something like this instead:

```
[Expert@FW:0]# fwaccel stat
+---------------------------------+-------+-------------+-----------------------------+
|Id|Name |Status |Interfaces |Features |
+---------------------------------+-------+-------------+-----------------------------+
|0 |SND |enabled |eth0,eth1 |Acceleration,Cryptography |
| | | | |Crypto: Tunnel,UDP,UDPencap,MD5, |
| | | | |SHA1,NULL,3DES,DES,CAST, |
| | | | |CAST-40,AES-128,AES-256,ESP, |
| | | | |LinkSelection,DynamicVPN, |
| | | | |NatTraversal,AES-XCBC,SHA256 |
+---------------------------------+-------+-------------+-----------------------------+
Accept Templates : disabled by Firewall
Layer Network disables template offloads from rule #7
Throughput acceleration still enabled.
Drop Templates : disabled
NAT Templates : disabled by Firewall
Layer Network disables template offloads from rule #7
Throughput acceleration still enabled.
```

# Figure 8-101: Checking Rulebase Templating – Templates Disabled

This means that rules 1-6 with an Accept action in your security policy are eligible
for Session Rate Acceleration/templating. An additional message **Throughput
acceleration still enabled** appears in the output in this case, clarifying that
SecureXL Throughput Acceleration (covered in Chapter 7) is unaffected by this
condition. Rule 7 is configured in such a way that it is not eligible for templating. _As a
result, all rules after rule 7 are also not eligible for templating._ In a later section we will