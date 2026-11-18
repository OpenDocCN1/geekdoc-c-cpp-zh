
## Table 7. The elements to be deleted

| Port traffic conditions | demand | 0 | 51 |
| --- | --- | --- | --- |
| Port distribution and berths case | barge | 1 | 51 |
| Natural conditions of port | frequency | 1 | 51 |
| Port | economic hinterland | 1 | 51 |
| Port traffic conditions | environment | 0 | 51 |
| Port distribution and berths case | container ship | 0 | 51 |
| Port traffic conditions | communications | 0 | 51 |
| Port | port facilities | 0 | 51 |
| Port distribution and berths case | TEU | 1 | 51 |
| Port | pier | 0 | 51 |
| Port | port traffic conditions | 0 | 51 |
| Port traffic conditions | global | 0 | 51 |
| Port distribution and berths case | length | 1 | 51 |
| Port distribution and berths case | synthesis | 1 | 51 |
| Port distribution and berths case | refined oil | 0 | 51 |

Since the target text is relatively small, the results of the analysis is incomplete and the accuracy rate is low. If there are large amount of text, we may improve the accuracy of ontology optimization.

## Table 8. Regular expression analysis result statistic.

| judgment method | ontology elements | elements need to delete | accuracy |
| --- | --- | --- | --- |
| Regular expression matching | 100 | 21 | 70% |

## 5 Conclusion

We proposed a hybrid approach for ontology maintenance (HOM). This approach makes use of lexical analysis, frequent itemset analysis and regular expression matching. Experiments are performed to verify the proposed methods. The experimental result shows that the proposed methods have optimized the domain ontology effectively. The accuracy rate is about 70%. In the future we will keep working on the HOM improvement.

## ACKNOWLEDGMENT

This work was supported by Shanghai Maritime University research fund project (No. 20130469), and by Shanghai Zhangjiang High-tech Industrial Development Zone Special Fund (ZJ2012-ZD-008), and by State Oceanic Administration China research fund project (201305026), and by Shanghai municipal education commission innovation projects (No. 12ZZ157).

## References

- 1. Stumme G. Maedche A. FCA-Merge: Bottom-up merging of ontologies[C]//IJCAI 2001. 1: 225-230.
- 2. Kalfoglou Y. Schorlemmer M. IF-Map: An ontology-mapping method based on information-flow theory[M]//Journal on data semantics I. Springer Berlin Heidelberg, 2003: 98-127.
- 3. Euzenat J. Le Bach T, Barrasa J, et al. State of the art on ontology alignment[J]. Knowledge Web Deliverable D 2004. 2: 2-3.
- 4. Hitzer P, Krötzsch M, Ehrig M, et al. What Is Ontology Merging?[C]//American Association for Artificial Intelligence, 2005.
- 5. Studer R, Benjamins V R, Fensel D. Knowledge engineering: principles and methods[J]. Data & Knowledge engineering, 1998, 25(1): 161-197.
- 6. C. Le, X. Wang. The research of ontology storage technology. School of Computer Science, Nanjing University of Posts and Telecommunications[J]. 2010.7.
- 7. C. Zong. Statistical natural language processing. Tsinghua University Press. 2008:14-17.
- 8. C. Zong. Statistical natural language processing. Tsinghua University Press. 2008:340-349.
- 9. Gruber. T. R. A translation approach to portable ontology specifications[J]. Knowledge acquisition. 1993, 5(2): 199-220.
- 10. Inokuchi A, Washio T, Motoda H. An apriori-based algorithm for mining frequent substructures from graph data[M]//Principles of Data Mining and Knowledge Discovery. Springer Berlin Heidelberg, 2000: 13-23.
- 11. Borgelt C. An Implementation of the FP-growth Algorithm[C]//Proceedings of the 1st international workshop on open source data mining: frequent pattern mining implementations. ACM, 2005: 1-5.
- 12. QiuXia Song. Jin Liu, et al. A Novel Automatic Ontology Construction Method Based on Web Data, IEEE IHH-MSP August 2014, Kitakyushu, Japan, pp722-766

## A FEC Allocation Method for Unequal Loss Protection of H.264/AVC Videos Based on Macroblock Index

Jung-Hung Wang, Jian-Min Wu, and Chow-Sing Lin†
Dept. of Computer Science and Information Engineering
National University of Tainan
Tainan 70005, Taiwan (R.O.C.)
† Email:mikelin@mail.nutn.edu.tw

Abstract. A variety of multimedia applications are becoming available on wireless networks nowadays. However, packet loss when transmitting videos over wireless networks is inevitable, and leads to error propagation in information of subsequent frames and a decline in picture quality. To solve the problems, this paper proposes an estimation method based on the H.264/AVC codecs smallest units of encoding and decoding to provide unequal loss protection and to allocate forward error correction (FEC) packets. We propose a Frame Macroblock Error Propagation Index (FMEPI) estimation method to determine the importance of frames. Moreover, the impact of overall video quality of an importance index according to the FMEPI to allocate different number of FEC packets. Our simulation results show that the FMEPI estimation method produces better video reconstruction quality when packet loss occurs.

Keywords: unequal loss protection; error propagation; error concealment; forward error correction; H.264/AVC

## 1 Introduction

When H.264/AVC video is transmitted over wireless networks, it must go through video encoding and be split into video packets via wireless network to send video frames. If the amount of packets exceed network load capability or network quality is unstable, packets may loss. There are many temporal and spatial dependencies between frames during H.264/AVC video coding. Packet loss causes incomplete frame transmission and leads to error propagation (EP) which results in poor video quality.

We discuss the problem on two aspects: decoding and network traffic. In the aspect of network traffic, the main method is Automatic Repeat reQuest (ARQ) [1]. ARQ sends an Acknowledgement (ACK) to confirm if data has been correctly received. If receiver is not correctly received data, and then the missing data repeatedly transmitted to receiver until successful.

In the aspect of decoding, the main method is forward Error Correction (FEC) [2]. FEC produces a certain amount of redundant packets for original data in advance. When receiver receives the data, assuming that the original data has been lost because of the transfer process, it can use redundant packets to recover the lost. In other words, the number of k original packets via the FEC encoder can be obtained the number of n - k redundant packets, and then the number of n packets for network transmission. If the packet loss occurs, it can use the FEC decoder to reconstruct the number of k packets.

Forward error correction effectively compensates for packet loss without the need for retransmission, which is more suitable for real-time video applications. Many studies have used FEC as a packet loss protection mechanism and the concept is usually divided into Equal Loss Protection (ELP) and Unequal Loss Protection (ULP) schemes. [3]

ELP [4] gives the same number of FEC packets to each frame in a group of pictures (GOP) so that I-frame and P-frame have the same number of FEC packets. Under the H.264/AVC video standard, the importance of each frame is different. If we give too less protection to the I-frame, the recovery of frames will be poor. If we give too much protection to the P-frame, network resources will be wasted. To solve this problem, many researchers have proposed ULP [5, 6] to compensate for lost packets.

Sun et al. [7] proposed the frame error protection index (FEPI) to decide the importance of each frame. This method uses some information to estimate the importance of each frame, such as motion vectors, motion compensation, and prediction modes. It is worth mentioning that the H.264/AVC codec process uses macroblocks (MBs) as the smallest units of encoding and decoding. If we use MBs of a frame as the potential error influence on its subsequent frame, the estimating importance of each frame would be more accurate.

In this paper, we propose the frame macroblock error protection index (FMEPI) to decide how important a frame is. It can be accurately identified that lost frames may cause error influence to other frames. The FMEPI uses unequal loss protection methods to give each frame the different amount of FEC packets. It uses information from video encoding and considers MBs as a foundation to estimate the importance of each frame.

The remainder of paper is organized as follows. In section 2 we introduce the proposed frame macroblock error propagation index. The experimental results and analyses are presented in section 3. Finally, the conclusion is presented in section 4.

## 2 Frame Macroblock Error Propagation Index

We propose a method which considers the degree of error propagation of frames and macroblocks: Frame Macroblock Error Propagation Index (FMEPI). The higher FMEPI a frame has, the more important it is. And the content of a frame is relative to other frames. Figure 1 shows that the architecture of this
