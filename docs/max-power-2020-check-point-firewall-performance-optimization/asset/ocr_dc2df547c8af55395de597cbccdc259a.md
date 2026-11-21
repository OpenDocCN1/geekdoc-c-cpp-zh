![](bbox=[0.12, 0.11, 0.81, 0.56])

Figure 9-126: Notification Alert Options for VPN Tunnel Failures

If there is a downside to the use of Permanent Tunnels, it is that tunnels are always kept up and keepalives being exchanged, even when the tunnels are not being actively used. This causes some slight CPU, memory, and bandwidth overhead on the firewall. However those three resources are relatively cheap in today’s world, and I feel the benefits far outweigh the costs in this case.

A serious limitation to Permanent Tunnels is that they can only be used between VPN peers that are Check Point firewalls. However Check Point does support the use of Dead Peer Detection (DPD) with interoperable third-party VPN peers, which can provide many of the same benefits of Permanent Tunnels. It is strongly recommended to enable DPD with third-party VPN peers assuming that they support it. Unfortunately the setup for DPD on the Check Point side is a bit convoluted, and involves editing hidden