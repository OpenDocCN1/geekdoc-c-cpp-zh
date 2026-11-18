The simulation experiments have shown that AODV has the best performance, in terms of the packet delivery radio, normalized routing overhead and average end-to-end delay. However, in the case that the number of sessions exceeds 10, AODV turns out to be a little bit worse than DSR in packet delivery radio and normalized routing overhead under the increase of sessions. By the way, PATAPro is developed to facilitate the protocol performance analysis, which is shown in the appendix of our paper.

# Acknowledgement

This work is supported by the research fund from the NSFC under Grant No. 61300237 and No. 61232016, the National Basic Research Program 973 under Grant No. 2011CB311808, Jiangsu Technology & Engineering Center of Meteorological Sensor Network in NUIST under Grant No. KDXG1301, Jiangsu Engineering Center of Network Monitoring in NUIST under Grant No. KJ1302, the 2013 Nanjing Project of Science and Technology Activities for Returning from Overseas, NUIST fund under Grant No. 8113003001, and the PAPD fund.

# References

+   1. Corson, S. and Macker, J.: Mobile Ad hoc Networking (MANET): Routing Protocol Performance Issues and Evaluation Considerations. IETF, RFC2501(1999)
+   2. Ismail, Z. and Hassan, R.: Effects of Packet Size on AODV Routing Protocol Implementation in Homogeneous and Heterogeneous MANET. In: the Third International Conference on Computational Intelligence, pp. 351-356 (2011)
+   3. Perkins, C. E. and Bhagwat, P.: Highly Dynamic Destination-Sequenced Distance Vector Routing (DSDV) for Mobile Computers. In: ACM SIGCOMM '94, pp. 34-44 (1994)
+   4. Johnson, D. B., Maltz, D. A.: The Dynamic Source Routing Protocol (DSR) for Mobile Hosts. In: RFC 4728, IETF, MANET Working Group Internet Draft (RFC4728) (2007)
+   5. Perkins, C., Belding-Royer, E., Das, S.: Ad hoc On-Demand Distance Vector (AODV) Routing. IETF MANET Working Group Internet Draft (RFC3561) (2002)
+   6. Lee, S. J., Gerla, M., and Toh, C. K.: A Simulation Study of Table-Driven and On-Demand Routing Protocols for Mobile Ad Hoc Networks. IEEE network, vol.13, no. 4, pp. 48-54, (1999)
+   7. Karthikeyan, N. and Karthik, S.: Performance analysis of the impact of broadcast mechanisms in AODV, DSR and DSDV. In: the 2013 International Conference on Pattern Recognition, pp. 144-151 (2013)
+   8. T. V. Project: The network simulator - ns-2. URL: http://www.isi.edu/nsnam/ns/.

# Appendix

We'd like to emphasize that it is complex to analyze the trace file by ns-2. To solve this problem and simplify the process of the experiments, we developed a tool named