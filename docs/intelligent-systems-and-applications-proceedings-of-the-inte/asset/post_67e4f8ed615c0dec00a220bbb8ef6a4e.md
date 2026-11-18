
- 23. J.M. Rabaey, M.J. Ammer, J.L. da Silva, D. Patel, and S. Roundy, “PicoRadio Supports Ad Hoc Ultra-Low Power Wireless Networking,” IEEE Computer, Vol. 33, Issue 7, pp. 42–48, 2000.

- 24. W. Heinzelman, A. Chandrakasan, and H. Balakrishnan, “An application-specific protocol architecture for wireless microsensor networks,” IEEE Transactions on Wireless Communications, Vol. 1, Issue 4, pp. 660–670, 2002.

- 25. S. Kulkarni, A. Iyer, and C.P. Rosenberg, “An address-light, integrated mac and routing protocol for wireless sensor networks,” IEEE/ACM Transactions on Networking, Vol. 14, Issue 4, pp. 793–806, 2006.

- 26. C. Savarese, J.M. Rabaey, and J. Beutel, “Locationing in distributed ad-hoc wireless sensor networks,” Proceedings of the USENIX Technical Annual, pp. 317–327, May 2002.

- 27. P. Gupta and P.R. Kumar, “The capacity of wireless networks,” IEEE Transactions on Information Theory, Vol. 46, Issue 2, pp. 388–404, 2000.

- 28. D.W. Gage, “Command control for many-robot systems,” Unmanned System Magazine, Vol. 10, Issue 4, pp. 28–34, 1992.

- 29. S. Megerian, F. Koushanfar, G. Qu, G. Veltri, and M. Potkonjak, “Exposure in wireless sensor networks: Theory and practical solutions,” Wireless Networks, Vol. 8, Issue 5, pp. 443–454, 2002.

- 30. Y. Zou and K. Chakrabarty, “Sensor deployment and target localization in distributed sensor networks,” IEEE Embedded Computer System, Vol. 3, Issue 1, pp. 61–91, 2004.

- 31. S. Megerian, F. Koushanfar, G. Qu, G. Veltri, and M. Potkonjak, “Exposure in wireless sensor networks: Theory and practical solutions,” Wireless Networks, Vol. 8, Issue 5, pp. 443–454, 2002.

- 32. X.-Y. Li, P.-J. Wan, and O. Frieder, “Coverage in wireless ad-hoc sensor networks,” IEEE Transactions on Computer, Vol. 52, pp. 753–763, 2003.

- 33. S. Meguerdichian, F. Koushanfar, M. Potkonjak, and M. Srivastava, “Coverage problems in wireless ad-hoc sensor networks,” Proceedings of IEEE Computer Communications, Anchorage, AK, pp. 115–121, April 2001.

- 34. G. Veltri, Q. Huang, G. Qu, and M. Potkonjak, “Minimal and maximal exposure path algorithms for wireless embedded sensor networks,” Proceedings of Embedded Networked Sensor Systems, Los Angeles, pp. 40–50, Nov. 2003.

- 35. S. Meguerdichian, F. Koushanfar, G. Qu, and M. Potkonjak, “Exposure in wireless ad-hoc sensor networks,” Proceedings of Mobile Computing and Networking, Rome, Italy, pp. 139–150, July 2001.

- 36. S.S. Dhillon, K. Chakrabarty, and S.S. Iyengar, “Sensor placement for grid coverage under imprecise detections,” Proceedings of 5th Information Fusion, Annapolis, MD, pp. 1–10, July 2002.

- 37. S. Puduri and G.S. Sukhatme, “Constrained coverage in mobile sensor networks,” Proceedings of Robotics and Automation, New Orleans, LA, pp. 40–50, April–May 2004.

- 38. N. Heo and P.K. Varshney, “A distributed self-spreading algorithm for mobile wireless sensor networks,” Proceedings of IEEE Wireless Communications and Networking, New Orleans, LA, pp. 1597–1602, March 2003.

- 39. G. Wang, G. Cao, and T. LaPorta, “A bidding protocol for deploying mobile sensors,” Proceedings of IEEE Network Protocols, Atlanta, GA, pp. 80–91, Nov. 2003.

- 40. R. Wu, J. He, T.J. Li, H. Shi, “Energy-efficient coverage hole self-repair in mobile sensor networks,” Proceedings of IEEE New Trends in Information and Service Science, Beijing, China, pp. 1279–1302, June 2009.

- 41. L.-C. Shu, Y.C. Lee, T.W. Song, and C.S. Yang “On-demand deployment algorithm for a hybrid sensor networks,” Proceedings of IEEE Embedded and Ubiquitous Computing, Shanghai, China, pp. 697–702, Dec. 2008.

- 42. Minghua Yang, Yuanda Cao, Li Tan, Jiong Yu, “A New Self-Deployment Algorithm in Hybrid Sensor Network,” Proceedings of IEEE Intelligent Information Technology Application, Shanghai, China, pp. 268–272, Dec. 2008.

- 43. I.M. Khan, N. Jabeur, S. Zeadally, “Hop-based approach for holes and boundary detection in wireless sensor networks,” IET Wireless Sensor Systems, Vol. 2, Issue 4, pp. 328–337, 2012.

- 44. H. Mahboubi, J. Habibi, A.G. Aghdam, K. Sayrafian-pour, “Distributed deployment strategies for improved coverage in a network of mobile sensors with prioritized sensing field,” IEEE Transactions on Industrial Informatics, Vol. 9, Issue 1, pp. 451–461, 2013.

## A Handover Prediction Mechanism Based on Mobility in LTE-A

Ying-Hong Wang¹, Kuo-Feng Huang² and Yi-Hsun Lin³
Department of Computer Science and Information Engineering,
Tamkang University, Taiwan, R.O.C.
¹inhon@mail.tku.edu.tw, ²sailer50569@gmail.com,
³kkidsle0803@gmail.com

Abstract. 3GPP Long Term Evolution-Advanced (LTE-A) defines a wireless network standard for high packet transmission rate and low packet latency provisions. When an user equipment (UE) moves away from signal range of serving cell may cause the received signal strength weakened, even if disconnected. To solve this problem, it is necessary to execute handover procedure. When executed handover procedure, it is may fail because too early handover, too late handover or handover to wrong cell and then occur packet loss or communication interruption problems. In this thesis, we propose predicted handover mechanism. User equipments provide history information for eNBs to estimate the user equipments's location and velocity. Based on history information, our proposed mechanism can achieve to handover the appropriate target cell. Although the target cell is not suitable for handover, our mechanism can execute handover and Ping-Pong handover. Finally, we improve the UE's QoS. And conducted a simulation integration, combined with the user equipment velocity prediction mechanism and trigger time adjustment mechanism. Experimental results show that compared with the standard user equipment handover process can significantly reduce the rate of handover failure and Ping-Pong handover.

Keywords: Handover, LTE-A, Handover failure rate, Ping-pong handover rate

### 1 Introduction

Since the user's mobility is inevitable, the reduction of the handover failure rate will be the key to improve quality of service. Therefore, accurate prediction and handover to the Target eNB is an important issue in LTE-A. Reducing the handover failure rate and ping-pong handover rate is the way that many papers focuses on, and the handover failure rate contains three cases which are too late handover, too early handover, and handover to wrong cell [1].

Although the existing Handover technique in LTE-A owns UE History Information, while using the Time UE stayed in cell, the eNB which stays longests is chosen as the Target, but the eNBs UE which passes by always connects but it doesn't stay long. As for the Handover which is too late, too early or call drop, it can do nothing with anyone [2–6].

This study bases on the 3GPP Release 10 UE History Information. It designs a Handover prediction mechanism improve the service quality by reducing handover failure rate and ping-pong handover rate. We propose advanced historical information, and add some parameters for the handover judgment and using to predict the Target eNB accurately [7].

The rest of this paper is organized as follows. In Section 2, we discuss information about Handover. In Section 3, we show the proposed model of our handover prediction mechanism based on mobility. Section 4 presents the simulation results, we show the superior of our approach and verify the effectiveness of the proposed scheme. Finally, we conclude this paper in Section 5.

### 2 Related Works

#### 2.1 Handover Procedure

The 3GPP LTE-A handover procedure is defined in [6]. In general is divided into four parts as shown in Fig. 1: UE measures the downlink signal strength and sends the measurement report to serving eNB (1), then processing Handover Preparation (2), Handover Execution (3) and Handover Completion (4) [8].

![](img/207b1156b3e1975e9436d1783250becc_1722_0.png)

**Fig. 1.** LTE-A Handover Procedure
