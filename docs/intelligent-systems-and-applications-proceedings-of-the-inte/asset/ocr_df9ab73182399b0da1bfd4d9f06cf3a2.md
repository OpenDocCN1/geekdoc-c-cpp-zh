# Scalable Routing Protocol for Wireless Sensor Networks Based on Gosper Islands *

Chi-Chang Chen¹, Yukon Chang², Jui-Ying Hung³, Jin-Hung Liang⁴

Department of Information Engineering, I-Shou University, Kaohsiung city 84001, Taiwan
¹cecchen@isu.edu.tw
²yukon@isu.edu.tw
³abscyutin@yahoo.com.tw
⁴hank6199@hotmail.com

**Abstract.** Most of the cluster-based routing protocols for wireless sensor networks (WSNs) use dynamic clustering approach, in which the clusters need to be reconstructed while the cluster heads are reselected after a number of rounds. This reconstruction procedure consumes a significant amount of extra energy due to the frequent exchange of control messages. In this study, we propose a hierarchical routing protocol for WSNs using static cluster construction with dynamic cluster-head selection. In the proposed protocol, called Hierarchical Hexagonal Clustering Mechanism (HHCM), the monitored region is tessellated by regular hexagons of the same size, and the sensors in each hexagon region are identified to form the first level clusters. In order to balance energy consumption, the cluster head of each cluster is selected according to the amount of current residual energy of the sensors in the cluster. The same approach is applied to the other higher levels of super-clusters, in which each super-cluster composes of seven lower level identical hexagons to form a hexagon-like region (a Gosper Island). Extensive simulation shows that HHCM is effective in saving energy and therefore significantly prolongs the network life time.

**Keywords:** Hierarchical Routing Protocol, Clustering Routing Protocol, Wireless Sensor Networks, Hexagon Tessellation, Gosper Island

# 1 Introduction

A wireless sensor network (WSN) consists of spatially distributed autonomous sensors that cooperatively monitor a deployed region for physical or environmental conditions, such as temperature, sound, vibration, pressure, motion, and pollutants. Sensor nodes are usually powered by battery with limited storage, on-board processing and radio capabilities. Minimizing the energy consumption of sensor nodes and maximizing the network lifetime are important issues for designing efficient WSN routing protocols.

* This work was partially supported by the Ministry of Science and Technology of Taiwan under contract MOST103-2221-E-214-033.