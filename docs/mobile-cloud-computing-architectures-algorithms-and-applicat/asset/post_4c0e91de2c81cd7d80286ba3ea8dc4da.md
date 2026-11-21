
| Step | Description |
|------|-------------|
| 1 | Start |
| 2 | Femtocell measures the received energy on macrocell uplink band. |
| 3 | Femtocell measures the dwell time, expected time, and the free spectrum band for data transmission. |
| 4 | If the available spectrum bandwidth for the femtocell is less than or equal to the bandwidth required for serving the user request. |
| 5 | Step 2 is executed until the available spectrum bandwidth for the femtocell is greater than the bandwidth required for serving the user request. |
| 6 | Else Step 8 is executed. |
| 7 | End If |
| 8 | If dwell time is greater than expected time. |
| 9 | Step 2 is executed until the dwell time is less than the expected time. |
| 10 | Else Femtocell activates processing and starts pilot transmission. |
| 11 | End If |
| 12 | Mobile is handed over from the macrocell to the femtocell. |
| 13 | Femtocell serves the mobile device until the call terminates. |
| 14 | Femtocell goes back to the idle mode and disables pilot and processing and repeats Step 2 |
| 15 | End |

A femtocell is in active mode if it has multiple connected mobile devices with it. When a femtocell is not in active mode, it can switch off its energy amplifier, RF transmitter, RF receiver, and other hardware performing functions such as data encryption and hardware authentication. It has been proved that the energy consumption of an active femtocell is 10.2 W and that of an idle femtocell is 6 W [13,14]. Thus, when a femtocell is switched off, there is a saving of its processing energy by 4 W. An energy-efficient handover scheme is proposed in Table 5.2 [14].

With the technique of switching off transmission in the absence of user traffic, the energy consumption of a femtocell base station can be effectively reduced. Comparative analyses of the user activity detection algorithm and the green handover algorithm based on different parameters are shown in Figures 5.3 through 5.8.

Figure 5.3 is the graphical representation of energy consumption with respect to data size ranging from 10 to 14.5 MB [14]. Generally, energy consumption decreases as the data size increases, as depicted in Figure 5.3. The energy utilization includes the total energy consumed by the femtocell base stations (i.e., FBSs), the macrocell base stations (i.e., MBSs), and user equipment (i.e., UEs existing in the network) [14]. The result shows that the green handover protocol achieves substantial savings in energy [13,14] because with the green protocol, frequent handover is minimized and the FBS stays in the idle mode [14].

It is observed that the Ashraf protocol [13] has more handover events than the green handover protocol [14]. The energy consumption of the Ashraf protocol is constant at 42 W [13,14], whereas that of the green handover protocol is less than 42 W [13,14]. Figure 5.4 is the graphical representation of energy consumption with respect to velocity of the user, ranging from 30 to 80 km/h. The energy consumption of the green handover protocol is less than that of the Ashraf protocol, as depicted in Figure 5.4 [13]. It is observed that the energy consumption drops as the velocity increases. It is also seen that the energy consumption is about 46 W if the velocity is 30 km/h, and it is about 41.28 W if the velocity is 80 km/h. Hence, the probability of keeping the FBS idle under the high-speed environment is high [14].

![](img/d3b5170e189cada47beca3ef7379bd74_134_0.png)
FIGURE 5.3 Data size versus energy consumption.

![](img/d3b5170e189cada47beca3ef7379bd74_134_1.png)
FIGURE 5.4 Velocity versus energy consumption.

Figure 5.5 is a graphical representation of the average handover latency (HL) [14], which is defined as the period of time required by user equipment (UE) to change its association from the current FBS/MBS to another one [13,14]. With a reduced number of handovers, HL also decreases. Figure 5.5 shows the variation of HL with data size ranging from 10 to 14.5 MB. It is observed from the figure that HL drops as the data size increases [14]. In case of green handover, HL is 325 ms for a data size of 10 MB and 74 ms for a data size of 15 MB, while the HL of the Ashraf protocol [13] is fixed at 360 ms [14], as seen from Figure 5.5. This is because a less frequent number of handover events occur.

![](img/d3b5170e189cada47beca3ef7379bd74_135_0.png)
FIGURE 5.5 Data size versus handover latency.

![](img/d3b5170e189cada47beca3ef7379bd74_135_1.png)
FIGURE 5.6 Velocity versus handover latency.

Figure 5.6 is graphical representation of the average HL as a function of the velocity of the UE ranging from 30 to 80 km/h [14]. It is observed that HL decreases as the velocity increases. In case of a green handover, the HL is 275 ms if the velocity is 30 km/h and 125 ms if the velocity is 80 km/h, while in the Ashraf protocol HL is fixed at 360 ms. According to Figure 5.6, the HL of the green protocol is better than that of the Ashraf protocol [13,14]. Figure 5.7 shows the packet loss ratio as a function of the data size ranging from 10 to 14.5 MB [14]. The packet loss ratio (PLR) is defined as the total number of lost packets to the total number of transmitted packet by the UE. Packet loss occurs when

![](img/d3b5170e189cada47beca3ef7379bd74_136_0.png)
FIGURE 5.7 Data size versus packet loss ratio.

![](img/d3b5170e189cada47beca3ef7379bd74_136_1.png)
FIGURE 5.8 Velocity versus Packet loss ratio.

TABLE 5.3 Comparison between User Activity Detection Algorithm and Green Handover Algorithm

| Comparison Parameters | User Activity Detection Algorithm | Green Handover Algorithm |
| :--- | :--- | :--- |
| Energy consumption | Due to frequent handovers from macrocell to femtocell, the energy consumption of this algorithm is quite high. | Due to less frequent handovers from macrocell to femtocell, the energy consumption of this algorithm is quite low compared to the user activity detection algorithm. |
| Handover latency | This algorithm involves frequent handover, which increases handover latency significantly. | This algorithm causes fewer handovers than the user activity detection algorithm and hence handover latency decreases significantly. |
| Packet loss ratio | With frequent handovers, the probability of packet loss increases. Thus, in this case the packet loss ratio is quite high. | In this case packet loss ratio is reduced as compared to the user activity detection algorithm. |

handover occurs [14]. PLR increases as the data size increases. It is observed that the PLR using the green protocol and Ashraf protocol is about 7% if the data size is 10 MB. The PLR in the green protocol and the Ashraf protocol is 11.67% and 11.5%, respectively, if the data size is 15 MB. The PLR of green protocol is less than that of the Ashraf protocol under various data sizes [14].

Figure 5.8 is a graphical representation of the PLR as a function of the velocity of the UE, ranging from 30 to 80 km/h. PLR increases with that increase in velocity.

The PLR of the green protocol is less than that of the Ashraf protocol under various velocities, as shown in Figure 5.8. It is considered that the PLR is 29% if the velocity is 80 km/h in the green handover protocol, and it is 33% if the velocity is 80 km/h in the Ashraf protocol [13,14]. Consequently, the PLR of the green handover protocol is less than that of the Ashraf protocol. The results of the graphical comparisons are presented in Table 5.3.

### 5.2.4 Green Mobile Device

The fast development of mobile devices and the increasing demand for high computational energy is a matter of concern for green mobile networks. Green techniques are implemented in mobile devices considering the energy demand, resource needs, traffic pattern, and user behavior. A dynamic resource allocation scheme based on user requirement prevents unnecessary resource and energy wastage designed for mobile devices [15,16]. The implementation of these techniques results in green mobile devices and thus green mobile networks.

### 5.2.5 Green Mobile Application and Services

The key goal of mobile networks is to offer satisfactory services to mobile users. Different techniques for green applications are discussed in Wang et al. [3]. Lu et al. [17] proposed an approach for reducing energy consumption of mobile applications and services. This approach uses data compression to reduce the size of the data being transmitted by eliminating redundant data. This results in processing a reduced volume of data, and therefore the process consumes lesser energy. Energy saving in VoIP service is proposed in
