
- 7. Canali, D., Cova, M., Vigna, G., Kruegel, C.: Prophiler: a fast filter for the large-scale detection of malicious web pages. In: Proceedings of the 20th international conference on World wide web. pp. 197–206 (2011)
- 8. Cherukuri, M., Mukkamala, S., Shin, D.: Detection of shellcodes in drive-by attacks using kernel machines. pp. 1–15 (2013)
- 9. Cova, M., Kruegel, C., Vigna, G.: Detection and analysis of drive-by-download attacks and malicious javascript code. In: Proceedings of the 19th international conference on World wide web. pp. 281–290 (2010)
- 10. Curtsinger, C., Livshits, B., Zorn, B., Seifert, C.: Zozzle: Low-overhead mostly static javascript malware detection. In: Proceedings of the Usenix Security Symposium (2011)
- 11. Dewald, A., Holz, T., Freiling, F.C.: Adsandbox: sandboxing javascript to fight malicious websites. In: Proceedings of the 2010 ACM Symposium on Applied Computing. pp. 1859–1864 (2010)
- 12. Egele, M., Wurzinger, P., Kruegel, C., Kirda, E.: Defending browsers against drive-by downloads: Mitigating heap-spraying code injection attacks. In: Detection of Intrusions and Malware, and Vulnerability Assessment. pp. 88–106 (2009)
- 13. Feinstein, B., Peck, D., SecureWorks, I.: Caffeine monkey: Automated collection, detection and analysis of malicious javascript. Black Hat USA 2007 (2007)
- 14. Grier, C., Ballard, L., Caballero, J., Chachra, N., Dietrich, C.J., Levchenko, K., Mavrommatis, P., McCoy, D., Nappa, A., Pitsiolis, A., et al.: Manufacturing compromise: the emergence of exploit-as-a-service. In: Proceedings of the 2012 ACM conference on Computer and communications security. pp. 821–832 (2012)
- 15. Invernizzi, L., Lee, S.J., Miskovic, S., Mellia, M., Torres, R., Kruegel, C., Saha, S., Vigna, G.: Naza: Detecting malware distribution in large-scale networks. (2014)
- 16. Kaplan, S., Livshits, B., Zorn, B., Seifert, C., Krusinger, C.: “nufos: Automatically detecting ’+’ string. fromcharcode (32)+” obfuscated”. tolowercase (’+’) javascript code (2011)
- 17. Nappa, A., Rafique, M.Z., Caballero, J.: Driving in the cloud: An analysis of drive-by download operations and abuse reporting. In: Detection of Intrusions and Malware, and Vulnerability Assessment. pp. 1–20 (2013)
- 18. Nappa, A., Rafique, M.Z., Caballero, J.: The malware dataset: identification and analysis of drive-by download operations. pp. 1–19 (2014)
- 19. Provos, N., McNamee, D., Mavrommatis, P., Wang, K., Modadugu, N., et al.: The ghost in the browser analysis of web-based malware. In: Proceedings of the first conference on First Workshop on Hot Topics in Understanding Botnets. pp. 4–4 (2007)
- 20. Rieck, K., Krueger, T., Dewald, A.: Cujo: efficient detection and prevention of drive-by-download attacks. In: Proceedings of the 26th Annual Computer Security Applications Conference. pp. 31–39 (2010)
- 21. Roesch, M., et al.: Snort: Lightweight intrusion detection for networks. In: LISA. vol. 99, pp. 229–238 (1999)
- 22. Stone-Gross, B., Cova, M., Kruegel, C., Vigna, G.: Piercing through the iframe. In: INFOCOM, 2011 Proceedings IEEE. pp. 411–415 (2011)
- 23. Suykens, J.A., Vandewalle, J.: Least squares support vector machine classifiers. vol. 9, pp. 293–300 (1999)
- 24. Xu, W., Zhang, F., Zhu, S.: Jstill: mostly static detection of obfuscated malicious javascript code. In: Proceedings of the third ACM conference on Data and application security and privacy. pp. 117–128 (2013)

## Detecting Malware in Malicious Virtual Machines Using Tensor Analysis Techniques

Ting-Yao Chang¹, Wei-Yu Lai¹, Tien-Ruey Hsiang¹, and Ching-Hao Mao² *

¹ National Taiwan University of Science and Technology, Taipei, Taiwan {m10010506,d01015005,trhsiang}@mail.ntust.edu.tw ² Institute for Information Industry, Taipei, Taiwan chmao@iii.org.tw

### Abstract

Since computers are universalized in every aspect of modern applications, detecting malware embedded in computer systems is essential in protecting user privacy, robustness of services, and data integrity. With the rapidly growing popularity of cloud computing technologies, although the underlying system virtualization enhances the protection of service systems, it also brings new security challenges. For example, it can be less cost-effective, both to the cloud vendor and the cloud service tenants, to independently execute security services with every virtualized system based on conventional security provisions. All virtualized tenants may depend on tenants’ service providers by means such as exhausting shared computing resources. In this paper, we focus on detecting malware running in virtual machines using the virtual machine introspection framework. The malware behaviors, in particular, the sequential system calls translated by the hypervisor of malware-infected virtual machines, are analyzed using tensor factorization techniques. By segmenting the system logs according to execution time or accumulated system call transition counts, our experiments shows that the proposed tensor-based detection approach can detect most types of malware with good accuracy using relatively short log segments.

### Keywords

malware detection, virtual machines, tensor

### 1 Introduction

Malware detection is of fundamental importance to modern day computer usage. Early detection of embedded malware in the system can reduce possible loss of data, loss of user privacy, unauthorized access, and other potential damages.

There are various categories of malware according to their purposes, such as worms, viruses, adware, and trojan horses. Szor [1] introduced attacking strategies of malware and defending approaches. Marpaung et al. [2] surveyed malware evasion techniques and possible mitigations.

Recently, due to the increasing popularity of cloud computing, virtualization has become a common practice for applications of all scales. In a cloud computing platform, host computers can be leased to multiple tenants in the form of virtual machines, and the pricing is often based on the amount computing resource consumption such as CPU time and memory. Therefore, it is essential that the clients are charged for their actual usage.

There can be security weaknesses to be exploited by attackers in poorly managed virtual machines. For example, Crisis is a malware known to infect virtual machines [3]. A malware-infected virtual machine may be used to exhaust computing resources or disrupt services of others. Therefore, both cloud operators and users must be aware of malware-infected virtual machines.

In this paper, malware residing in virtual machines are detected using tensor analysis techniques. The operation of malware is translated by the hypervisor as a sequence of system calls. The sequential logs are segmented according to either time periods or accumulated transition counts. The experimental results show that most malware categories under consideration can be detected with good accuracy by either log segmentation approach.

The remainder of the log is organized as follows. In Section 2, we introduce malware detection techniques and tensor operations. Section 3 describes our procedure for detecting malware. The evaluation of the proposed approach is shown in Section 4. Finally, we conclude this paper in Section 5.

### 2 Related Work

Many studies provide overviews on advances in malware analysis. Shabtai et al. [4] conducted a survey on common machine learning based approaches of malware detection. They provided a general taxonomy according to file representation methods, feature selection methods, and classification algorithms.

Bazrafshan et al. [5] studied heuristic malware detection methods based on adopted malware features such as API calls, N-grams, and hybrid features.

Egele et al. [6] focused on dynamic malware detection methods. [6] classified the detection techniques into three types: API/function based methods, information flow based methods, and instruction trace based methods. They also discussed the implementation strategies of these techniques and compared related software tools.

In modeling malware behaviors, Bruschi et al. [7] used control-flow graph matching to detect metamorphic malicious code embedded inside a program. Hu et al. [8] implemented a malware detection platform using function-call graphs since these graph representations are known to be more robust against low-level code obfuscation techniques. Their approach is based on comparing function-call graphs of malware. Considering most graph database query approaches focused on exact graph matching that tend to result in scalability problems, they developed a graph indexing method to speed up graph similarity computation.

Leach [9] investigated the mixed usage of control-flow graphs and resource consumption information in modeling program behavior. [9] used the combined
