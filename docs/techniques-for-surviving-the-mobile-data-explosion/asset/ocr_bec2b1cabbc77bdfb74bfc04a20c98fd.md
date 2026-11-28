![](bbox=[0.206, 0.102, 0.792, 0.273])

# FIGURE 6.4 Layers in core network.

![](bbox=[0.12, 0.35, 0.88, 0.48])

# FIGURE 6.5 Proxy location in core network.

cellular protocols and invisible to the user-level IP network that connects the mobile device to the Internet. The application-level objects (e.g., a web-based request for playing a video) are contained in even higher-layer protocols above the user-level IP.

The introduction of a transparent application proxy that can modify the application-level content needs to be done by deploying an application-level proxy in the user-level IP network. Since this user-level IP network is transparent to the backhaul, this network needs to be introduced not into the backhaul, but on the service network belonging to the mobile network operator.

Figure 6.5 shows how the proxy would be introduced for the 3rd Generation Partnership Project (3GPP) networks. The 3GPP network architecture follows a model where the cellular network terminates at a device called the Gateway GPRS Support Node (GGSN). The application-level proxy for content transformation can be deployed in the part of the network between the GGSN and the Internet, which is the place where other types of services offered by the mobile network operator would be located.

The equivalent termination point of the cellular network for LTE networks is called Packet Data Network Gateway (PDN-GW) and that for CDMA networks is called the PDSN (Packet Data Serving Node). The application-level