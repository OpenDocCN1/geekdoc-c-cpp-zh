inal facts exist.
Step3. Collect and preserve criminal case related direct evidences, i.e. log files and packets connection records in the edge router of a user.
Step4. Analyze the criminal case by using the related direct evidences and testimony recording to confirm the range of suspects.
Step5. According to the range of suspects, inform and ask suspects about the content of a criminal case.
Step6. Compare the results of Step 5 and Step 6 to determine the suspicion rate.

![](bbox=[0.18, 0.23, 0.82, 0.45])

Fig. 4. The new investigation procedure

# 4 A validation example for DDoS by proxy server

In 2007, a real case of DDoS attack had occurred, and the attacker uses proxy servers to hide its IP address. The proxy DDoS attack is shown in Figure 5. The company B is an attacker, he used a proxy program to connect proxy servers through an edge router, and attacked the web site. The web site belongs to Company C, and it is managed and maintained by Company A. In 2007/11/21 to 2007/12/10, the staff of Company B created a DDoS program, and launched DDoS attack to the web site of C by this program. Since the web site was built on Company A, the DDoS attack also damage to Company A. The attacker sent the numerous requested packets to Company A through proxy servers, which caused the system resources of Company A depleted. In 2007/11/21, Company A discovered there were some abnormal traffic flows from 61.225.5.223 and 61.223.2.8, and discovered the attack target was the web site of company C. After that, Company A intercepted the abnormal traffic flows by using Wireshark, and discovered some abnormal packets coming from proxy servers of 122.127.211.102 and 220.140.113.30. After analyzing and tracing, Company A discovered some source IP addresses coming from Taiwan. Therefore, Company A and Company C reported this criminal case to the criminal bureau of Taiwan. When the investigator found some IP addresses were applied and used by Company B from ISP, they obtained 14 hosts and 1 NAS host from Company B by executing search and