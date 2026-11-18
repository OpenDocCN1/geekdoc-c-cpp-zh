interference in between two nodes. And Table 1 shows the routing table of the ZigBee wireless sensor network.

![](bbox=[0.23, 0.12, 0.76, 0.45])

Fig. 7 Desired 2nd Generation CMS network with hybrid wired and wireless sensor networks

# Table 1. Routing Table for the 2nd Generation CMS

| | S1 | S2 | S3 | S4 | S5 | S6 |
|---|---|---|---|---|---|---|
| S1 | 0 | 3 | 2 | 2 | 4 | 4 |
| S2 | 3 | 0 | 1 | 1 | 2 | 2 |
| S3 | 2 | 1 | 0 | 1 | 2 | 2 |
| S4 | 2 | 1 | 1 | 0 | 2 | 2 |
| S5 | 4 | 2 | 2 | 2 | 0 | 1 |
| S6 | 4 | 2 | 2 | 2 | 1 | 0 |

# 3.3 Cloud Services for CMS and Sensor Networks

Cloud services tested for the CMS include (a) a Cloud-based software "LogMeln" for remote access to collected sensor data and CMS's embedded computer, (b) Drop-box cloud storage for synchronizing sensor data with CERL remote management and data server, (c) Remote restart of CMS embedded computer, and (d) Wake-on-LAN for turn on or awaken CMS embedded computer through a network message. With this hybrid RS485 and wireless mesh sensor network, the communication and networking system it should provide the following functionalities:

+   - Use TCP connections point-to-point communication between the CMS server and remote management node
+   - Remote management node (Browser TCP/IP) ⇔ Cloud Login ⇔ WiFi