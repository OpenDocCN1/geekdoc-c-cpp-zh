+   • Disconnected information—An information node receives new information about an asset, for example, through its user interface. It stores the update locally. Because there is no linkage to the other information entries about this asset that are stored in various information collections dotted around the organization’s information nodes, there is no easy way to propagate this update to the other copies. The result is that, over time, the copies become inconsistent.

# Solution

Create a specialized information node where the information assets can be consolidated and managed, plus providing a base from which to synchronize the values in other information nodes.

This information node is called an information asset hub. It becomes the authoritative source of these information assets.

Figure 5.55 shows the internals of the information asset hub.

![](bbox=[0.05, 0.4, 0.85, 0.77])

Figure 5.55 Schematic of an information asset hub.

The numbers on the diagram in Figure 5.55 refer to these notes:

+   1. Most information collections contain information assets, although there may be references and summaries of relevant INFORMATION EVENTS and INFORMATION ACTIVITIES.