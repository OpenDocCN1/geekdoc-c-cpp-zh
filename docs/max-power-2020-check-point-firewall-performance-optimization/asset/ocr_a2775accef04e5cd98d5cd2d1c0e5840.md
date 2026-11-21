Question: Do all my interfaces have an RX-DRP rate less than 0.1%?
`netstat -ni`
(Divide RX-DRP by RX-OK and multiply by 100 to calculate the RX-DRP percentage for each physical interface)

Question: Is User Space Firewall (USFW) enabled on my firewall?
Answer: Run the `lsmod` command and see the following screenshot for interpretation of the results on an 8-core firewall with the default 2/6 CoreXL split:

```
[Expert@FW:0]# lsmod
Module        Size
vrrp_lkmod    299136
8021q         56592
vmmemctl      44456
button        40480
bfd_lkmod     187648
adpmod        14107144
wrpmod        43648
fwmod         48409412
simmod_0      18540592
bridge        103528
llc           42160
USFW Enabled
```

```
[Expert@FW:0]# lsmod
Module        Size
vrrp_lkmod    299136
vmmemctl      44456
button        40480
bfd_lkmod     187648
adpmod        14107144
wrpmod        43648
fw_5          48409412
fw_4          48409412
fw_3          48409412
fw_2          48409412
fw_1          48409412
fw_0          48409412
simmod_0      18540592
bridge        103528
llc           42160
USFW Disabled
```

Figure 6-61: Using `lsmod` to Check USFW State on an 8-core Firewall