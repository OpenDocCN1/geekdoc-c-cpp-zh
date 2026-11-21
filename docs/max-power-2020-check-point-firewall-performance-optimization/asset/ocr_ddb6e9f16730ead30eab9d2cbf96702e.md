that don't exist in your internal network, and each one of these individual packets is getting looped 255 times between the core router and the firewall. This looping effect repeatedly crashed entire networks when the Code Red and Nimda worms got loose inside various networks during the 1990's, and it took weeks for some organizations to fully recover and have a functional network again. There are two solutions to this problem:

+   1) On the firewall, only route the specific RFC1918 networks you are actually using to your internal core router. In our example the only RFC1918 related routes on the firewall should be for 192.168.0.0/21, 192.168.9.0/24, and 192.168.10.0/24.

+   2) If you *must* supernet all the RFC1918 routes from your firewall to core router, then add the following Null0 routes on your core router:

+   - 192.168.0.0/16 -> Null0
+   - 172.16.0.0/12 -> Null0
+   - 10.0.0.0/8 -> Null0

![](bbox=[0.135, 0.505, 0.205, 0.555])

**WARNING: Schedule a maintenance window before adding the Null0 route!**

If you are using any RFC1918 address space on your firewall DMZ networks (or accessing these RFC1918 networks through site-to-site VPNs), make sure to add specific static routes to those networks on your core router (with a firewall as the next hop) before adding the Null0 routes above! Also if using a dynamic routing protocol in your network such as OSPF, make sure the static Null0 route does not get redistributed! Also keep in mind in a dynamic routing scenario that if not all directly-connected & static routes are being redistributed correctly, traffic to legitimate RFC1918 networks that is currently “riding” the default route will stop working when the Null0 route is added!

# ICMP: Canary in the Coal Mine

ICMP isn't just all about *ping* and *traceroute*; the various type and code values of ICMP datagrams can sometimes indicate that performance-impacting conditions are