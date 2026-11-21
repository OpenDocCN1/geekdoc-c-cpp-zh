```
[Expert@fw:0]# fw ctl conttab
<(outbound, src=[172.31.128.251,40870], dest=[8.8.8.8,53], UDP);
18/40 rule=0, service=domain-udp(333), Ifnsin=2, Ifnsout=2, conn
modules: RTM2>
<(inbound, src=[192.0.2.222,1247], dest=[146.20.132.177,80], TCP);
3587/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366),
Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1059], dest=[23.35.204.171,80], TCP);
3554/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366),
Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1162], dest=[74.125.124.113,80], TCP);
3559/3600 rule=7, tcp state=TCP_ESTABLISHED, service=http(366),
Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
<(inbound, src=[192.0.2.222,1474], dest=[172.217.1.70,443], TCP);
3572/3600 rule=7, tcp state=TCP_ESTABLISHED, service=https(368),
Ifnsin=1, Ifnsout=2, conn modules: NAT, RTM2, SeqVerifier>
```

Figure 4-45: Using fw ctl conttab to View Connection Idle Timers

The fw ctl conttab command does have a few limitations to be aware of,
mainly that sometimes the idle timers may show nonsensical values (to be fixed in a
future Jumbo HFA, see CheckMates here: R80.20 strange behaviour - random TCP
session timeout values - fw ctl conttab) and that in some cases fw ctl conttab will
only show connections from the lowest-numbered Firewall Worker instance, and not all
of them as mentioned here: sk126573: Incorrect output of “fw ctl conttab” when CoreXL
is enabled.

Another useful tool that can provide further visibility into precisely who is hogging
slots in the connections table is the “Check Point Top Talkers” script by Craig Dods:
http://expert-mode.blogspot.com/2013/05/checkpoint-top-talkers-script-display.html.