| no. | call | segment |
| --- | --- | --- |
| 1 | A | |
| 2 | B | |
| 3 | A | |
| 4 | C | |
| 5 | D | |
| 6 | A | segment1 |
| 7 | B | |
| 8 | B | |
| 9 | C | |
| 10 | C | |
| 11 | D | |
| 12 | A | |
| 13 | B | |
| 14 | D | |
| 15 | D | segment4 |

| | A | B | C | D |
| --- | --- | --- | --- | --- |
| A | 0 | 2 | 1 | 0 |
| B | 1 | 0 | 0 | 0 |
| C | 0 | 0 | 0 | 1 |
| D | 1 | 0 | 0 | 0 |

| | A | B | C | D |
| --- | --- | --- | --- | --- |
| A | 0 | 2 | 1 | 0 |
| B | 1 | 0 | 0 | 1 |
| C | 0 | 0 | 0 | 1 |
| D | 1 | 0 | 1 | 0 |

| | A | B | C | D |
| --- | --- | --- | --- | --- |
| A | 0 | 2 | 1 | 0 |
| B | 1 | 0 | 0 | 1 |
| C | 0 | 0 | 1 | 2 |
| D | 2 | 0 | 1 | 0 |

| | A | B | C | D |
| --- | --- | --- | --- | --- |
| A | 0 | 3 | 1 | 1 |
| B | 1 | 0 | 0 | 2 |
| C | 0 | 0 | 1 | 2 |
| D | 2 | 0 | 1 | 0 |

Fig. 5. An example of log segmentation with k=2

![](bbox=[0.2, 0.38, 0.82, 0.68])

Fig. 6. Detection accuracy using counting-based log segmentation.

# 5 Conclusions and Future Work

The popularization of virtualization technologies, which form the foundation of the cloud computing architecture, creates new challenges of computer and information security. Malicious virtual machines not only place users' data at risk, but also can be utilized to disrupt other cloud tenants' services. This paper studies the use of tensor analysis techniques in detecting malware. The malware