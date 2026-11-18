![](bbox=[0.09, 0.08, 0.84, 0.33])

FIGURE 15.2 Layout of floor 1 of the Duthie Whyte (WY) building and measurement locations. Measurement results in a throughput map.

# # DEPLOYING HIGH-PERFORMANCE WLANS

Although physical layer (PHY), medium access control (MAC), and upper protocol layers individually play an important role in determining WLAN performance, research has shown that WLANs optimized on a single-layered protocol architecture do not provide high performance, especially for multimedia applications [209, 224, 300, 322]. To overcome network performance problems, CLD approaches (sharing information between two or more protocol layers) have been shown to be very promising and have attracted a lot of attention in recent years. When deploying high-performance WLANs, system designers and planners need to adopt a CLD framework to improve network performance. A CLD framework for estimating as well as improving WLAN performance was developed in this book (Chapter 12). This section presents guidelines for improving WLAN performance using CLD optimization.

# ## Joint PHY-MAC Layer Design

CLD approaches are needed to optimize WLAN system performance. This book has developed a joint PHY-MAC CLD framework to improve WLAN performance. The MAC protocol developed in the proposed framework is channel-aware buffer unit multiple access (C-BUMA), which is a cross-layer MAC protocol developed as a minor modification of the BUMA protocol (Chapter 12). Analysis results from the “Simulation