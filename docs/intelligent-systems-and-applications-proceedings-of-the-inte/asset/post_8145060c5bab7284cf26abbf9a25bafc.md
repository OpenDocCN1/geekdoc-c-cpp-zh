
![](img/207b1156b3e1975e9436d1783250becc_859_0.png)

Fig. 4. Detection accuracy using time-based log segmentation.

An example is illustrated in Fig. 5, where the log is shown on the left and four system calls A, B, C and D are sequentially logged. In the example, the segmentation threshold k is set to 2. Therefore, the first log segment contains the first 7 records since the system call transition A → B has occurred twice, the second segment contains the first 12 records since the system call transition D → A has just accumulated twice, etc.

In our experiments, we tested the detection accuracy with various segmentation threshold k. The settings are listed in Table 3.

Table 3. Count parameter

| set | para-c1 | para-c2 | para-c3 | para-c4 | para-c5 | para-c6 | para-c7 |
|---|---|---|---|---|---|---|---|
| period(count) | 40 | 45 | 50 | 55 | 60 | 65 | 70 |

The resulting detection accuracies for each malware category are shown in Fig. 6. Fig. 6 shows that a larger segmentation threshold improves the detection accuracies in every malware category. The counting-based segmentation is less suitable in detecting dialers and worms. However, when the segmentation threshold is greater than 60, the counting-based log segmentation is able to accurately detect malware at 83.7% on average.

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

![](img/207b1156b3e1975e9436d1783250becc_860_0.png)

Fig. 6. Detection accuracy using counting-based log segmentation.

## 5 Conclusions and Future Work

The popularization of virtualization technologies, which form the foundation of the cloud computing architecture, creates new challenges of computer and information security. Malicious virtual machines not only place users' data at risk, but also can be utilized to disrupt other cloud tenants' services. This paper studies the use of tensor analysis techniques in detecting malware. The malware behaviors can be recorded using a virtual machine introspection framework. We segment the sequential malware log data using two approaches, one is based on iterative time periods, and the other is based on accumulative system call transition counts. The experiments show that the proposed tensor analysis applications can effectively detect malware in most malware categories using either data segmentation approach.

Currently, the implementation of introspection framework used in this study is primitive. We would like to improve the framework to better translate the behaviors of malware-infected virtual machines. Also, since this study mainly considers system call related features, we would like to explore other parameters to be incorporated in order to improve detection results.

## References

- 1. Szor, P.: The art of computer virus research and defense. Pearson Education (2005)
- 2. Marparng, J., Sain, M., Lee, H.J.: Survey on malware evasion techniques: State of the art and challenges. In: The 14th International Conference on Advanced Communication Technology (ICACT). (2012) 744-749
- 3. Schwartz, M.: Malware rides on virtual machines. Information Week (2012)
- 4. Shabtai, A., Moskovitch, R., Elovici, Y., Glezer, C.: Detection of malicious code by applying machine learning classifiers on static features: A state-of-the-art survey. Information Security Technical Report 14 (2009) 16-29
- 5. Bazrafshan, Z., Hashemi, H., Fard, S., Hamzeh, A.: A survey on heuristic malware detection techniques. In: The 5th Conference on Information and Knowledge Technology (IKT). (2013) 113-120
- 6. Egele, M., Scholte, T., Kirda, E., Kruegel, C.: A survey on automated dynamic malware-analysis techniques and tools. ACM Computing Surveys 44 (2008) 6:1-6:42
- 7. Bruschl, D., Martignoni, L., Monga, M.: Detecting self-mutating malware using control-flow graph matching. Proceedings of the Third International Conference on Detection of Intrusions and Malware & Vulnerability Assessment (2006) 129-143
- 8. Hu, X., Chuneh, T., Shin, K.G.: Large-scale malware indexing using function-call graphs. Proceedings of the 16th ACM conference on Computer and communications security (2009) 611-620
- 9. Leach, K.: Barley: Modelling program behavior with resource usage. In: The 43rd Annual IEEE/IFIP Conference on Dependable Systems and Networks Workshop (DSN-W). (2013) 1-4
- 10. Dolan-Gavitt, B., Leek, T., Zhivich, M., Giffin, J., Lee, W.: Virtuoso: Narrowing the semantic gap in virtual machine introspection. In: IEEE Symposium on Security and Privacy (SP). (2011) 297-312
- 11. Lengyel, T.K., Neumann, J., Maresca, S., Payne, B.D., Kiayias, A.: Virtual machine introspection in a hybrid honeypot architecture. In: Proceedings of the 5th USENIX conference on Cyber Security Experimentation and Test. (2012) 5
- 12. Xen: The leading open source system virtualization platform. (`http://www.xenproject.org/`)
- 13. Roberts, A., McClatchey, R., Liaqat, S., Edwards, N., Wray, M.: Poster: Introducing pathogen: A real-time virtual machine introspection framework. In: Proceedings of the 2013 ACM SIGSAC Conference on Computer and Communications Security. CCS '13 (2013) 1429-1432
- 14. Harshman, R.A.: Foundations of the parafac procedure: models and conditions for an ‘explanatory’ multimodal factor analysis. UCLA Working Papers in Phonetics (1970)
- 15. Tucker, L.R.: Some mathematical notes on three-mode factor analysis. Psychometrika 31 (1966) 279-311
- 16. Carroll, J.D., Chang, J.: Analysis of individual differences in multidimensional scaling via an n-way generalization of “eckart-young” decomposition. Psychometrika 35 (1970) 283-319
- 17. Harshman, R.A.: Parafac2: Mathematical and technical notes. UCLA working papers in phonetics 22 (1972) 30-44
- 18. Carroll, J.D., Pruzansky, S., Kruskal, J.B.: Candelinc: A general approach to multidimensional analysis of many-way arrays with linear constraints on parameters. Psychometrika 45 (1980) 3-24
- 19. Harshman, R.A.: Models for analysis of asymmetrical relationships among n objects or stimuli. In: First Joint Meeting of the Psychometric Society and the Society for Mathematical Psychology. McMaster University, Hamilton, Ontario. (1978)
- 20. Harshman, R.A., Lundy, M.E.: Uniqueness proof for a family of models sharing features of tucker’s three-mode factor analysis and parafac/candecomp. Psychometrika 61 (1996) 133-154
- 21. Koutra, D., Papalexakis, E., Faloutsos, C.: Tensorsplat: Spotting latent anomalies in time. In: The 16th Panhellenic Conference on Informatics (PCI). (2012) 144-149
- 22. Mao, H.H., Wu, C.J., Papalexakis, E.E., Faloutsos, C., Lee, K.C., Kao, T.C.: Malspot: Multi2 malicious network behavior patterns analysis. In: Advances in Knowledge Discovery and Data Mining. Springer (2014) 1-14
- 23. Glass, K., Colbaugh, R., Plank, M.: Automatically identifying the sources of large internet events. In: IEEE International Conference on Intelligence and Security Informatics (ISI). (2010) 108-113
- 24. Kolda, T.G., Bader, B.W.: Tensor decompositions and applications. SIAM review 51 (2009) 455-500
- 25. Apap, F., Honig, A., Hershkop, S., Eskin, E., Stolfo, S.: Detecting malicious software by monitoring anomalous windows registry accesses. In: Wespi, A., Vigna, G., Deri, L., eds.: Recent Advances in Intrusion Detection. Volume 2516 of Lecture Notes in Computer Science. Springer Berlin Heidelberg (2002) 36-53
- 26. Clam antivirus. (http://www.clamav.net/lang/en/)

