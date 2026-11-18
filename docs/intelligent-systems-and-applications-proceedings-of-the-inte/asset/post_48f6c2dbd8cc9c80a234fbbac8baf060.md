
- model based on subtractive clustering for road header performance prediction", Elsevier Science, pp. 111–120, 2013.
- Mohammad Ilyas and Imad Mahgoub, “Handbook of Sensor Networks: Compact Wireless and Wired Sensing Systems”, CRC PRESS, 2005.
- Song Mao, Chenglin Zhao, Zheng Zhou, and Yabin Ye, “An Improved Fuzzy Unequal Clustering Algorithm for Wireless Sensor Network”, Springer Science and Business Media, pp. 206–214, 2013.

## Study on time synchronization algorithm for structural health monitoring based on wireless sensor networks

Qingjian Liang¹, Sai JF², Ping Gao¹, Xin Xu¹, Jin Wang²

¹ Xinzhou Meteorology bureau of Shanxi Province, Xinzhou, China, 034000 ² Jiangsu Engineering Center of Network Monitoring, Nanjing University of Information Science and Technology, Nanjing, China, 210044

jisal@nuist.edu.cn

Abstract. To meet the special requirements of time synchronization for structural health monitoring based on wireless sensor networks, this paper proposed an improved FTSP time synchronization algorithm to exclude the disturbance of the outliers. The algorithm determines the weight values according to the regression residuals. Using those weights, an ordinary least square method based on iteratively re-weighted is applied to estimate the regression coefficients, which can reduce outliers' negative impact on the parameter estimates. Compared with the original FTSP protocol, the results show that the proposed algorithm can effectively eliminate the interference of outliers and improve the accuracy of time synchronization. Meanwhile, the time synchronization error is controlled in millisecond, which can meet the time synchronization requirements in structural health monitoring.

Keywords: Time synchronization, flooding time synchronization protocol, wireless sensor networks, structural health monitoring.

### 1 Introduction

In recent years, wireless sensor networks (WSNs) based structural health monitoring (SHM) technology, which can realize bridge, architecture, aviation structure damage identification and detection of wireless way, save the cost and increase efficiency, and gradually become a research focus in the field. In wireless sensor networks for structural health monitoring, time synchronization mechanism is an important supporting technology, such as synchronous collection and TDMA communication, data fusion technology based on time synchronization and the premise, and precision of time synchronization directly affects the performance of the structural health monitoring.

For now, existing time synchronization algorithm in wireless sensor networks are mainly based on the receiver-recipient RBS algorithm [1], based on the sender-recipient TPSN [2] two-way synchronization protocol, one-way time synchronization algorithm based on the sender-recipient DMTS [3] and the flooding time synchronization protocol (FTSP) [4]. In wireless sensor networks for structural health monitoring of time synchronization mechanism research, literature [5] on the basis of the study of RBS and DMTS, proposed to improve the time synchronization protocol, applied in structural health monitoring of civil engineering. Literature [6] will improve FTSP algorithm applied in the bridge structural health monitoring system, obtain the synchronization precision of the subtle level, and satisfy the demand of the system. Literature [7] FTSP algorithm was applied to Imote2 node, gain time synchronization error is an average of 10 us, the largest 80 us time error, verify the feasibility of FTSP algorithm in structural health monitoring, and points out that the time synchronization accuracy of FTSP is much higher than the required precision of time synchronization in the structural health monitoring.

From the existing time synchronization of structural health monitoring, FTSP time synchronization protocol has the characteristics of high precision and low cost, can meet the demand of structural health monitoring of synchronization. But FTSP algorithm also has shortcomings, that is easily affected by abnormal data, time drift rate increase, affect the synchronization effect.

Structure of this article will focus on monitoring the time synchronization requirements, an improved FTSP algorithm, the maximum to eliminate the influence of abnormal data, while maintaining the high precision, low cost and stability of the time synchronization at the same time.

### 2 The flooding time synchronization protocol

FTSP synchronization mechanism is the core idea is through linear regression algorithm to compensate the drift of sensor node hardware clock, which realize the time synchronization between the nodes in the network.

### 2.1 FTSP time synchronization mechanism

FTSP synchronization protocol implement the sending node using a one-way broadcast messages to accept, the time synchronization between the nodes to the sender, the cluster head nodes, as a network of global standard time node or the source node. Then periodic broadcast synchronous package and reliable time synchronization was achieved by linear regression. Specific steps are as follows:

- (1) Source node sender (time) radio synchronous package, the complete lead code byte after launch, at the MAC layer marking multiple timestamp, after standardized correction [8] get time scale \(T_{send}\) and record the synchronous package. Each send a new synchronous package, sync the serial number of the SeqNum automatically add 1;
- (2) The receiver node record time lead code finally arrived, after standardized correction accepted time scale \(T_{receive}\);
- (3) The receiver node according to obtain the time scale of \(T_{arrive}\) and \(T_{send}\), calculated the local clock and the clock offset between the sending nodes \(T_{offset} = T_{arrive} - T_{send}\), and set up a local time and clock time scale to offset \((T_{arrive}, T_{offset})\). The time scale for reference point can also be called synchronization. The receiver node receives multiple synchronous information; multiple synchronous reference point can be obtained;
- (4) Each receiving node to maintain a local linear regression table, can be stored n synchronous reference point (in FTSP take n = 8). According to the eight reference point linear regression calculation, get the clock skew drift rate, so as to adjust the local clock and the sending node (cluster nodes) clock synchronization.

FTSP features: it combines the advantages of two-way synchronization and unidirectional broadcasting, the flood level radio synchronization package structure, reduce the synchronous communication overhead, the network topology changes and the root node failure has better robustness. FTSP using MAC timestamp, standardized correction and linear regression time offset, drift, reduce the uncertain transmission delay.

### 2.2 The linear regression process of FTSP

FTSP time synchronization method is mainly achieved by linear regression. Through linear regression in the table (Normalization reference point \((T_{arrive}, T_{offset})\)), using the Ordinary Least Square (OLS) to construct the best fitting line, get the clock skew drift rate. On the basis of the regression line skew, permitted error in time interval, the node can directly calculate the clock offset between nodes at a certain moment, so as to adjust the local clock and clock synchronization between the sending nodes in order to achieve. Skew clock drift and node clock synchronization formula as shown below:

\[
skew = \frac{\sum_{i=1}^{n} (T_{arrive_i} - \overline{T_{arrive}})(T_{offset_i} - \overline{T_{offset}})}{\sum_{i=1}^{n} (T_{offset_i} - \overline{T_{offset}})^2}, n = 8 \quad (1)
\]

\[
T_{global} = T_{local} + \overline{T_{offset}} + skew * (T_{local} - \overline{T_{arrive}}) \quad (2)
\]

Among them \(T_{global}\) is adjusted to get the global time, \(T_{local}\) for the node's local time. \(T_{send}\) for the sender to send time scale, \(T_{receive}\) for the receiver to receive time scale, \(T_{offset} = T_{arrive} - T_{send}\) is the clock offset. \(\overline{T_{arrive}}\), \(\overline{T_{offset}}\) is the average of \(T_{arrive}\) and \(T_{offset}\), respectively.
