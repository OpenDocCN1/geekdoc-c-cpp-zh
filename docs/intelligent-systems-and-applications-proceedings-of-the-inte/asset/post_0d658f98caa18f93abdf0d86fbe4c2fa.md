
## Acknowledgement

This work was supported by Ministry of Science and Technology, Taiwan, Republic of China under Grant No. MOST101-2221-E-009-034-MY2.

## References

- [1] B. Molina, V. Ruiz, I. Alonso, C. Palau, J. Guerri, and M. Esteve. “A closer look at a content delivery network implementation”. In Electrotechnical Conference, 2004. MELECON 2004. Proceedings of the 12th IEEE Mediterranean, volume 2, pages 685 – 688, Dept. of Commun., Univ. Politecnica de Valencia, Spain, May 2004.
- [2] F. Presti, N. Bartolini, and C. Petrioli. “Dynamic replica placement and user request redirection in content delivery networks”. In IEEE International Conference on Communications, volume 3, pages 1495–1501, Dubrovnik, Croatia, May 2005.
- [3] “NoSQL DEFINITION”. Reference at http://nosql-database.org/.
- [4] G. Pallis, A. Vakali. “Insight and perspectives for content delivery networks”, Communications of the ACM, volume 49, pages 101–106, New York, USA, January 2006.
- [5] S. Adler, “The slashdot effect: an analysis of three Internet publications”, Linux Gazette Issue, 38, 1999. Available at ldp.dv.ru/LDP/LG/Issue38/adler1.html.
- [6] M. Arlitt, T. Jin. “A Workload Characterization Study of 1998 World Cup Web Site”, IEEE Network, volume 14, pages 30–37, May/June 2000.
- [7] “ACID”. Reference at http://en.wikipedia.org/wiki/ACID.
- [8] Couchbase white paper, “Making the shift from Relational to NoSQL”. Reference at http://info.couchbase.com/Relational-to-NoSQL.html.
- [9] L. Bonnet, A. Laurent, M. Sala, B. Laurent, “Reduce, You Say: What NoSQL Can Do for Data Aggregation and BI in Large Repositories”, Database and Expert Systems Applications (DEXA), pages 483-488, Aug. 29 2011-Sept. 2 2011.
- [10] “MongoDB for the PHP Mind, Part 3”. Reference at http://blog.mongodb.org/post/35133050249/mongodb-for-the-php-mind-part-3.
- [11] Apache JMeter. Reference at http://jmeter.apache.org/.
- [12] Yishan Li, S. Manoharan. “A performance comparison of SQL and NoSQL databases”, Communications, Computers and Signal Processing (PaCRIM), pages 15-19, 27-29 Aug. 2013.

## A Novel Hash-Based RFID Grouping Authentication Protocol on Tag Groups and Multiple Readers

Jian Shen<sup>1,2</sup>, Haowen Tan<sup>2</sup>, Yongjun Ren<sup>2</sup>, Yuhui Zheng<sup>2</sup>, Jin Wang<sup>2</sup>

<sup>1</sup> Jiangsu Technology & Engineering Center of Meteorological Sensor Network, Nanjing University of Information Science & Technology, Nanjing 210044, China
<sup>2</sup> Jiangsu Engineering Center of Network Monitoring, School of Computer and Software, Nanjing University of Information Science & Technology, Nanjing 210044, China
s_shenjian@126.com

**Abstract.** Recently, several grouping protocols have been proposed to manage RFID authentication process in the occasion of identifying large numbers of passive tags simultaneously, which is a relatively hot topic in market promotion. In these protocols, however, the identifiers of tags are unsafely transmitted, which is vulnerable to privacy information leakage through eavesdropping. On the other hand, these protocols suffer from tracking problem. In this paper, we propose a novel hash-based grouping authentication protocol on tag groups and multiple readers. In our design, the RFID system is capable of identifying specific tag groups according to real requirements. The messages transmitted between RFID entities are under protection to avoid tracking and eavesdropping. We present two types of verifying methods for the backend processing system (BPS). In addition, mutual authentication is available between the BPS and readers. Moreover, anti-cloning tags. The security analysis shows that our protocol is resistant to various attacks and achieves wide compliance for low-cost passive tags.

**Keywords:** RFID, grouping protocol, multiple readers, tag groups.

## 1 Introduction

A basic RFID system composes of RFID tag, reader and the backend processing system (BPS). RFID tag is a kind of microchip with an antenna for radio communication. The microchip itself can be made in small size according to detailed requirements. Note that the RFID tags are not capable of communicating with the BPS directly. Instead, the reader acts as a communicating channel between the BPS and tags. Due to low cost, passive tags are only capable of conducting very basic computational operations [1, 2, 3].

Passive RFID tags have bright prospect in many areas [4]. For example, in the super market, customers are supposed to finish their payment as quickly as they can rather than stand in a long queue and wait until the cashier has scanned everything they buy one by one. It is convenient for both the stores and customers. So does it in toll stations and hospitals [3, 5, 6].

* The corresponding author

In the research of RFID authentication, great achievement has been made in the occasion of single tag and two tags. The authentication of multiple tags and tag groups remains hotspot since it is more close to the real application. Some grouping protocols have been proposed in the assumption that large numbers of low-cost passive tags are under authentication simultaneously [7].

However, security risks and privacy leakage are threats to the RFID system. The RFID tags are unable to conduct complex encryptions and computations. Another important part is that the adversary is able to trace specific tags through eavesdropping. In order to solve this problem, identifiers of RFID tags are set to be changed periodically [8]. Other disposable tags attached on the cheap goods in the stores can be killed by the reader, which enforces consumer privacy effectively, but eliminates all the post-purchase benefits of RFID for the consumer. For inexpensive and inconsequential goods like a bottle of pure water or some cookies, killing tag may be considered as a suitable solution [9]. However, the killing method based on goods with higher value will meet with difficulty and irrationality. As a result, it is in great demand to design efficient and highly-secured grouping authentication protocol in the purpose of guaranteeing the entire system [10].

This paper is organized as follows. In the following section, the related original protocols are presented in brief. The detailed description of our grouping authentication protocol is shown in Section 3. The security analysis of the protocol is described in Section 4. Then we conclude this paper in Section 5.

## 2 Related Work

In 2004, A. Juels proposed “Yoking Proof” to solve the simultaneously scanning problem in the occasion of two tags [1]. In this scheme the reader contacts with the two tags and acquires the necessary information in order to generate a proof which shows the existing of two tags at the same time. It is the first time that the grouping authentication is proposed. However, this protocol has its security weakness. J. Saito and K. Sakurai [3] pointed out that Yoking Proof is vulnerable to replay attack and gave out “yoking proof using timestamp” to prevent the reuse of previous messages. Not long after this S. Piramuthu [10] claimed that J. Saito and K. Sakurai’s proof still showed no resistance against replay attack and presented a novel proof to resist replay attack. In 2008, “Reading Order Independent Yoking Proof” [11] is presented. In this protocol, the verifier does not need to predefine the reading sequence of the tags before verification, which is a big advancement and it actually meets the real needs.

In 2013, “Grouping-Proofs-Based Authentication Protocol for Distributed RFID Systems” [12] is proposed. Considering the complex application environment, this protocol gives solutions to different authentication circumstances, especially the scenario with more than one reader and many tag groups. However, this protocol is dependent on reading order of the tags. The RFID system has to define a certain scanning sequence ahead of time. When meeting with emergency situations, it is not applicable for the BPS to function well. S. Sundaresan, R. Robin and W. Zhou [13]
