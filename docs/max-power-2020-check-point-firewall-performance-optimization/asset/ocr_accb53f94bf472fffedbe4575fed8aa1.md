```
example would be: fw up_execute src=129.82.102.32 dst=2.3.2.2
dport=21 ipp=6
```

While Packet Mode searches and fw up_execute can tell you exactly how a policy will be applied, it cannot tell you how Gaia will route traffic associated with that connection. Even if your policy permits a certain connection, if the routing configured in Gaia is not correct the connection will fail. To test routing use the ip route get command from expert mode on the firewall like this:

```
[Expert@fw:0]# ip route get 129.82.102.32
129.82.102.32 via 172.31.128.1 dev eth1 src 172.31.128.251
cache mtu 1500 advmss 1460 hoplimit 64
[Expert@fw:0]#
```

# Figure 8-123: Testing the Gaia Routing Table with ip route get

Another prior technique for testing policies was using the packet injector tool pinj to craft the exact traffic you want to test (complete with IP addresses and port numbers), then inject it into the firewall and watch what happens. Once successfully injected, the packet is treated like any other packet that arrived at the firewall and will be evaluated against policies, create the usual log entries, and if accepted will go through all four firewall processing points (i/oO). Very handy when you don't have access to the systems involved to launch test traffic, yet still want to see whether the firewall will handle certain traffic the way you expect. By using the pinj tool, not only will you be able to see if the packet was allowed by the firewall, but also exactly how Gaia routed it. Unfortunately at press time the pinj tool was only supported for R80.10 and earlier firewalls, and it does not work on R80.20+ at all. See here for the latest updates: sk110865: Check Point Packet Injector.

One other tool that can be used if pinj is unavailable is tcptraceroute; for our example we would invoke it as follows: tcptraceroute -4 -T -p 21
2.3.2.2: