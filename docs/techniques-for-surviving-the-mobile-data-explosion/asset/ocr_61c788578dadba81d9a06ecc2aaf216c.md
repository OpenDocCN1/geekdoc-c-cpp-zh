![](bbox=[0.13, 0.1, 0.87, 0.23])

FIGURE 6.8 Structure of mobile backhaul and core sites.

# 6.7 CONSOLIDATION IN CORE NETWORKS

While bandwidth is an issue in mobile backhaul, it is not as significant an issue in core networks. On the other hand, reducing the cost of operation is always an important aspect in both backhaul and core networks. Given the layering of functionality in the backhaul and core network, the general approach of consolidation can be used effectively in the backhaul and core networks to reduce the cost of operation.

The consolidation approach works well with portions of the backhaul and core network where there is high-speed connectivity. In other words, this cost reduction measure is applicable where bandwidth is plentiful. The idea behind consolidation would be to concentrate most of the functions in a central location. Such a consolidation would generally be cheaper from an operational cost perspective.

Figure 6.8 shows how the general architecture of the mobile backhaul and core network is used to implement the three layers shown in Figure 6.1. Let us consider that portion of the core network that is interconnected using fiber optics technology. In order to implement the three-layered solution, there will be up to three types of networking devices required at each of the location as shown in the figure. At any site, there may be more than one device performing the roles defined by the cellular network specifications (e.g., RNCs of 3GPP system), devices performing the role of the underlay network (e.g., IP routers) and devices performing the role of optical switching and transmission. The different locations will be connected together by high-speed optical links that are shown using bold lines in the figure. The number of each type of device that is present depends on the specific architecture of the network element that has been rolled out. The links that are leading out of the left-most and right-most sites indicate the connections to other types of networks (e.g., to equipment at the cell tower for air network interfaces, or to external networks).

Since the optical links provide high-bandwidth and low-latency communication between the different sites, the network function can be consolidated into a single location as shown in Figure 6.9.