# # An efficient honeypot based malware classification system

Chia-Mei Chen¹, Gu-Hsin Lai²*

¹ Department of Information Management, National Sun Yat-sen University, Kaohsiung, Taiwan.

² Department of Information Management, Chinese Culture University, Taipei, Taiwan.
cchen@mail.nsysu.edu.tw
Lgx4@ulive.pccu.edu.tw

**Abstract.** The best way to detect new malware or their variants is malware classification. Static and dynamic analysis are most common ways for malware classification. Dynamic analysis is behavior based analysis approach, analysts perform malware in a sandbox (usually in a virtual machine) to observe their behavior. Static analysis is signature based analysis approach, analysis either applies reverse engineering approach or analyses binary code directly to get the signatures of malware. While deployment of honeypot in organizations have become popular, more and more malware which contain source codes and binary files could be captured. Most existing malware analysis approaches focused on analyzing of only single binary file that do not suitable for malware captured by honeypot. Therefore, a classification system for honeypot captured malware is needed in organizations. Moreover, as the number of captured malware increases, analysis and forensics become a new challenge. For IT security staff, how to identify which malware is new or serious attack which needs advanced analysis, and which malware is out-of-date attack which could be ignored from a great volume of captured malware is a critical issue.

In paper, a novel classification approach for honeypot captured malware is proposed. The proposed approach analyzes features extracted from file structure of malware, file name, malware source code and binary file. An efficient incremental malware algorithm is developed to replace traditional hierarchical clustering algorithm for clustering malware.

**Keywords:** Static Analysis, Malware Classification, Incremental Clustering.

# ## 1 Introduction

Face the increasing malware, network security staffs should not only need to have ability to detect security events but also understand the purpose and target of attackers. Security staffs need to know which attack is old and could use existing methods to solve, and which attack is new or serious that need advanced analysis. Understanding the behavior of attackers is very important for security and forensic staffs, it help