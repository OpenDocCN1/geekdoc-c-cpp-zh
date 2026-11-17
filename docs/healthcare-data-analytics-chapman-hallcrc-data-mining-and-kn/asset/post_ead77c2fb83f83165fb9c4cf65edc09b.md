
[248] D. Weinland, R. Ronfard, and E. Boyer. A survey of vision-based methods for action representation, segmentation, and recognition. *Computer Vision and Image Understanding*, 115(2):224–241, 2011.

[249] Miles Wernick, Yongyi Yang, Jovan Brankov, Grigori Yourganov, and Stephen Strother. Machine learning in medical imaging. *Signal Processing Magazine, IEEE*, 27(4):25–38, 2010.

[250] Christopher Williams and Matthias Seeger. Using the Nyström method to speed up kernel machines. In *Advances in Neural Information Processing Systems 13*. Citeseer, 2001.

[251] D. Wilson and C. Atkeson. Simultaneous tracking and activity recognition (STAR) using many anonymous, binary sensors. *Pervasive Computing*, pages 329–334, 2005.

[252] J. Wilson, B.N. Walker, J. Lindsay, C. Cambias, and F. Dellaert. Swan: System for wearable audio navigation. In *11th IEEE International Symposium on Wearable Computers*, pages 91–98. IEEE, 2007.

[253] J.M. Winters and Yu Wang. Wearable sensors and telerehabilitation. *Engineering in Medicine and Biology Magazine, IEEE*, 22(3):56–65, May–June 2003.

[254] A. Wood, J. Stankovic, G. Virone, L. Selavo, Zhiming He, Qihua Cao, Thao Doan, Yafeng Wu, Lei Fang, and R. Stoleru. Context-aware wireless sensor networks for assisted living and residential monitoring. *Network, IEEE*, 22(4):26–33, July–Aug. 2008.

[255] A. Wood, G. Virone, T. Doan, Q. Cao, L. Selavo, Y. Wu, L. Fang, Z. He, S. Lin, and J. Stankovic. Alarm-net: Wireless sensor networks for assisted-living and residential monitoring. Technical report, Department of Computer Science, University of Virginia, 2006.

[256] G. Wu and S. Xue. Portable precimpact fall detector with inertial sensors. *IEEE Transactions on Neural Systems and Rehabilitation Engineering*, 16(2):178–183, 2008.

[257] Winston Wu, Lawrence Au, Brett Jordan, Thanos Stathopoulos, Maxim Batlin, William Kaiser, Alireza Vahdatpour, Majid Sarrafzadeh, Meika Fang, and Joshua Chodosh. The smartcane system: an assistive device for geriatrics. In *International Conference on Body Area Networks*, pages 1–4, 2008.

[258] A.Y. Yang, R. Jafari, S.S. Sastry, and R. Bajcsy. Distributed recognition of human actions using wearable motion sensor networks. *Journal of Ambient Intelligence and Smart Environments*, 1(2):103–115, 2009.

[259] J. Yin, Q. Yang, and J.J. Pan. Sensor-based abnormal human-activity detection. *IEEE Transactions on Knowledge and Data Engineering*, 20(8):1082–1090, 2008.

[260] Zerrin Yumak-Kasap, Yu Chen, and Pearl Pu. Emosonic: An emotion-aware social network for emotional wellbeing. In *CHI2012 Workshop Emotion Interaction Design and Emotional Wellbeing*, 2012.

[261] Chengqi Zhang and Shichao Zhang. *Association Rule Mining: Models and Algorithms*. Springer-Verlag, 2002.

[262] X. Zhuang, J. Huang, G. Potamianos, and M. Hasegawa-Johnson. Acoustic fall detection using Gaussian mixture models and gmm supervectors. In *IEEE International Conference on Acoustics, Speech and Signal Processing, ICASSP 2009*, pages 69–72. IEEE, 2009.

[263] ZigBee. Zigbee. http://www.digi.com/technology/rf-articles/wireless-zigbee.jsp, 2014.

## Chapter 17

## Fraud Detection in Healthcare

Varun Chandola
Department of Computer Science & Engineering
State University of New York at Buffalo
Buffalo, NY
chandola@buffalo.edu

Jack Schryver
UT-Battelle LLC
Oak Ridge National Laboratory
Oakridge, TN
schryverjc@ornl.gov

Sreenivas Sukumar
UT-Battelle LLC
Oak Ridge National Laboratory
Oakridge, TN
sukumarsr@ornl.gov

- 17.1 Introduction .................................................................... 578
- 17.2 Understanding Fraud in the Healthcare System ............................ 579
- 17.3 Definition and Types of Healthcare Fraud ................................ 580
- 17.4 Identifying Healthcare Fraud from Data .................................. 582
  - 17.4.1 Types of Data ........................................................ 583
  - 17.4.2 Challenges ........................................................... 584
- 17.5 Knowledge Discovery-Based Solutions for Identifying Fraud ............. 585
  - 17.5.1 Identifying Fraudulent Episodes .................................... 585
  - 17.5.2 Identifying Fraudulent Claims ...................................... 586
    - 17.5.2.1 A Bayesian Approach to Identifying Fraudulent Claims .... 587
    - 17.5.2.2 Non-Bayesian Approaches .................................... 587
  - 17.5.3 Identifying Fraudulent Providers ................................... 588
    - 17.5.3.1 Analyzing Networks for Identifying Coordinated Frauds .... 588
    - 17.5.3.2 Constructing a Provider Social Network ..................... 589
    - 17.5.3.3 Relevance for Identifying Fraud .............................. 591
  - 17.5.4 Temporal Modeling for Identifying Fraudulent Behavior ............ 593
    - 17.5.4.1 Change-Point Detection with Statistical Process Control Techniques .... 593
    - 17.5.4.2 Anomaly Detection Using the CUSUM Statistic .............. 594
    - 17.5.4.3 Supervised Learning for Classifying Provider Profiles .... 595
- 17.6 Conclusions .................................................................... 596
- Bibliography ........................................................................ 596

## 17.1 Introduction

Healthcare fraud has been one of the biggest problem faced by United States, and almost every other nation, costing tens of billions of dollars a year. With growing healthcare expenditure, currently estimated to exceed $3 trillion in 2014 [21], the threat of healthcare fraud is increasing at an alarming pace. The complexity of the healthcare domain, which includes multiple sets of participants, including healthcare providers, beneficiaries (patients), and insurance companies, makes the problem of detecting healthcare fraud equally challenging and sets it apart from other similar areas such as credit card [7] and auto insurance fraud detection [16].

Healthcare spending in the United States is one of the key issues targeted by policy makers, owing to the fact that it is a major contributor to the high national debt levels that are projected for next two decades. In 2008, the total healthcare spending in the United States was 15.2% of its GDP (highest in the world), and is expected to reach as much as 19.5% by 2017 [3]. But while the healthcare costs have risen (by as much as 131% in the past decade), the quality of healthcare in the United States has not seen comparable improvements (see Figure 17.1) [32].

![](img/50a51346ec471db6f667fc996890a01c_593_0.png)

FIGURE 17.1: Life expectancy compared to per-capita healthcare spending for 2008, in the United States and the next 19 wealthiest countries by total GDP [22]. Size of the bubbles indicate the relative healthcare costs as a percent of GDP.

Experts agree that inefficiencies in the current healthcare system, resulting in unprecedented amounts of waste, is the Primary driver for the discrepancy between the spending in the healthcare domain [17]. Recent studies estimate that close to 30% (~ $765 billion in 2009) of total healthcare spending in the United States is wasted. Some reports show even higher proportion of waste (closer to 50%) [15]. This waste can be attributed to many factors such as unnecessary services, fraud, excessive administrative costs, and inefficiencies in healthcare delivery. Recent policy changes such as the Patient Protection and Affordable Care Act and the emphasis on greater transparency and accessibility into federal programs have underscored the importance of understanding the healthcare data to address this wastage.

Data is an integral part of healthcare. In fact, the recent McKinsey report on Big Data [25] values the potential of healthcare data at $300 billion per year. A significant portion of this value is attributed to the ability to combat healthcare fraud. The problem of healthcare fraud coupled with the available data has been a very attractive target for data analysis and data mining community. The major advantages of data-driven fraud detection system are: (i) automatic extraction of fraud patterns from data, (ii) prioritization of suspicious cases for law enforcement agencies, and (iii) identification of new types of fraud for which no known “signatures” exist. We discuss the problem of fraud in healthcare and existing data-driven methods for fraud detection in this chapter. Given the recent scrutiny of the inefficiencies in the US healthcare system, identifying fraud has been on the forefront of the efforts towards reducing the healthcare costs. In this chapter we will focus on understanding the issue of healthcare fraud in detail, and review methods that have been proposed in the literature to combat this issue using data-driven approach. The rest of the chapter is organized as follows: Section 17.2 introduces the problem of healthcare fraud detection including the relationship between different entities within the healthcare ecosystem. Section 17.3 discusses the different ways in which fraud is committed. We describe the available data in Section 17.4. We provide an overview of existing methods for healthcare fraud detection in Section 17.5.

## 17.2 Understanding Fraud in the Healthcare System

One of the key factors for the inefficiencies mentioned above is the presence of rampant fraud in the healthcare system. Several estimates have pointed out that close to 10% of the total money wasted in the healthcare sector in the United States can be attributed to healthcare fraud [2] (see Figure 17.2). For the year 2009 this amounted to nearly 75 Billion USD! Similar estimates have been reported for recent years as well. While policy makers are careful in distinguishing between fraud and abuse, the latter being the exploitation of the weaknesses in the system while not explicitly breaking any laws, one can argue that the two forms of wastage can be considered as fraud in general. Abuse may be considered as fraud, which is even more challenging to detect. In fact, in 1996 the US Department of Health and Human Services (HHS) established the Health Care Fraud and Abuse Control (HCFAC) program to combat fraud and abuse as a single problem. Overall, the combination of fraud and abuse constitute one of the primary drivers of inefficiencies in the healthcare system, costing the healthcare system in the range of $100 to $175 billion annually.

While the other reasons shown in Figure 17.2 have only recently attracted attention, detecting healthcare fraud and abuse has been on the radar of the healthcare lawmakers and enforcement agencies for many years [34]. Unfortunately, owing to the complexity of the healthcare sector, only a small fraction of the losses are recovered by steps taken by enforcement programs such as HCFAC. Recent estimates suggest that less than 5% of losses from fraud and abuse are recovered every year. For example, in 2007, HCFAC collected $1.8 billion in fraudulent claims [1], which is close to 1% of the total fraud committed that year. While such estimates portray a dismal picture of the state of art in healthcare fraud detection, they also indicate the opportunities for innovations in the fraud detection area. Before investigating the issue of healthcare fraud we first describe how the healthcare system is typically setup. While, the healthcare system varies across countries, we are going to focus on the US healthcare system. The healthcare ecosystem can be divided into three groups of actors:

- 1. Beneficiaries—The individuals who seek medical attention in the form of medical services, drugs, and equipment (commonly known as healthcare). Most individuals in the United States (close to 84% in 2010) are covered through some type of “insurance” to pay for their medical needs for a monthly premium.

1 Health Insurance Portability and Accountability Act of 1996 (HIPAA)
