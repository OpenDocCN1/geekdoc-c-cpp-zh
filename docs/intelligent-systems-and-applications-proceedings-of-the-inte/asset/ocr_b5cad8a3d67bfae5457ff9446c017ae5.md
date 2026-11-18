# # A Fast Window-based Scalar Multiplication Algorithm for Elliptic Curve Cryptography in Wireless Sensor Networks

Hung-Nan Ye, Kuochen Wang, Rong-Hong Jan, Yuh-Jyh Hu, Yu-Chee Tseng, and Yi-Huai Hsu

Department of Computer Science
National Chiao Tung University
Hsinchu, Taiwan 300

hnyeh0430@gmail.com
{kwang, rhjan, yhu, yctseng}@cs.nctu.edu.tw
vince010549.cs99@nctu.edu.tw

**Abstract.** In this paper, we propose an **enhanced window-based mutual opposite form** (EW-MOF) for scalar multiplication with ECC in WSNs. The proposed EW-MOF combines MOF with an enhanced window method that can reduce not only pre-computation time and memory usage, but also average key generation time that includes pre-computation time in each sensor node. Our analysis has shown that the proposed EW-MOF requires a smaller number of essential pre-computed points than the one's complement. Therefore, it is very suitable for WSNs. Simulation results show that the proposed EW-MOF is 24.69% faster than the one's complement method, which is the best method available, in the average key generation time of ECC that includes pre-computation time under different field sizes. In summary, the proposed EW-MOF is more feasible than the one's complement for wireless sensor networks in terms of key generation time and power saving.

**Keywords:** Elliptic curve cryptography, mutual opposite form, one's complement, scalar multiplication, window method.

# ## 1 Introduction

Wireless sensor networks (WSNs) are formed by a large number of sensor nodes which have features of small size, low cost, low power consumption, and limited computation and communication capabilities [1]. Each sensor node is used to collect data from the environment and to transmit data back to the sink. In recent years, these devices are extensively used for realizing smart environments with automation of control systems and are also finding various applications in the area of smart homes, transportation, industrial automation, and health-care monitoring [2], which have security issues that