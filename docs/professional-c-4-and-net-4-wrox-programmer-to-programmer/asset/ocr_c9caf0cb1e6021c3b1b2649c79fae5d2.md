> In past releases of PNRP there was a third type of cloud, site local. This is no longer used and is not covered in this chapter.

You can discover what clouds you are connected to with the following command:

```
netsh p2p pnrp cloud show list
```

A typical result is shown in Figure 45-5.

![](bbox=[0.156, 0.254, 0.623, 0.386])

# FIGURE 45-5

Figure 45-5 shows that a single cloud is available, and that it is a link local cloud. You can tell this from both the name and the Scope value, which is 3 for link local clouds and 1 for global clouds. To connect to a global cloud you must have a global IPv6 address. The computer used to generate Figure 45-5 does not have one, which is why only a local cloud is available.

Clouds may be in one of the following states:

+   > Active — If the state of a cloud is active, you can use it to publish and resolve peer names.
+   > Alone — If the peer you are querying the cloud from is not connected to any other peers, it will have a state of alone.
+   > No Net — If the peer is not connected to a network, the cloud state may change from active to no net.
+   > Synchronizing — Clouds will be in the synchronizing state when the peer is connecting to them. This state will change to another state extremely quickly because this connection does not take long, so you will probably never see a cloud in this state.
+   > Virtual — The PNRP service connects to clouds only as required by peer name registration and resolution. If a cloud connection has been inactive for more than 15 minutes it may enter the virtual state.

> If you experience network connectivity problems you should check your firewall in case it is preventing local network traffic over the UDP ports 3540 or 1900. UDP port 3540 is used by PNRP, and UDP port 1900 is used by the Simple Service Discovery Protocol (SSDP), which in turn is used by the PNRP service (as well as UPnP devices).

# PNRP in Windows 7

With Windows 7, PNRP makes use of a new component called the Distributed Routing Table (DRT). This component is responsible for determining the structure of the keys used by PNRP, the default implementation of which is the PNRP ID previously described. By using the DRT API it is possible to define an