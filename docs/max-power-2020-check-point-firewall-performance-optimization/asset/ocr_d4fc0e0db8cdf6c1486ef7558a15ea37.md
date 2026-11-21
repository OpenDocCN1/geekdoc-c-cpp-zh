```
tcpdump -eni any "ip[6:2] & 0x1fff!=0"
```

Any traffic appearing in this output is fragmented; notice that the –e option to tcpdump will also show you the source MAC address of the entity that sent the fragmented packet to the firewall, in order to help you trace the fragmented packet back to its origin. To deliberately create fragments and verify that your tcpdump command is working, run this command from expert mode while the tcpdump is executing:

```
ping -M want -s 3100 <IP>.
```

The only way to correct this situation is to ensure a consistent MTU value is in use throughout your internal and DMZ networks. In the real world when a large amount of internal traffic is improperly fragmented, it is usually due a misconfigured MTU on a router somewhere. I’ve seen correcting an internal MTU issue such as this make a noticeable difference in firewall performance. Of course there are situations where low MTUs are legitimately present due to legacy private network connections to partners or vendors (i.e. 56Kbps lines, dialup lines & ISDN).

If you are concerned about fragments impacting the performance of the firewall, it is possible to forbid IP fragments from crossing the firewall at all. Because fragmented packets no longer directly impact the acceleration status of connections in R80.20+, it is unlikely that performing the following adjustment will result in any noticeable gain in firewall performance, but is included here for the sake of completeness.

![](bbox=[0.13, 0.59, 0.21, 0.64])

> > If a large portion of your network’s legitimate production traffic is fragmented, forbidding fragments on the firewall will cause a massive outage. Run the `tcpdump` commands mentioned earlier and MAKE SURE that you don’t have legitimate production traffic in your network that is fragmented, before you decide to try forbidding IP fragments!

Fragments can be disabled in the SmartConsole by selecting “Inspection Settings”: