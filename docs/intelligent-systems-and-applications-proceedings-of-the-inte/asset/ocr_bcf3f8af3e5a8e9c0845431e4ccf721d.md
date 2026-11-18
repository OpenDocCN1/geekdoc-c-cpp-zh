# The Research of Experimental State Feedback Mechanism Based on Windows API – Take Cloud Security Experimental Platform for Instance

Yun-Ting Ching¹ and Yi-Ming Chen²

Department of Information Management, National Central University Jhongli City, Taoyuan County baniacching@gmail.com¹ cym@ee.ncu.edu.tw²

# Abstract

With the rapid development of Internet, many personalized services also rise and bring many business opportunities. In addition to leveraging personalized service recommendation in e-commerce, the demand of personalized services also appear in personalized e-learning applications. Though there are many academic literatures and mechanisms about how do we access and identify user's action behaviors, still this information is not enough to give the details of user's operating behavior to be used to provide personalized services. To overcome this shortcoming, in this paper, we present a method to capture the users operating behaviors in Windows environments. We name it the Experimental Status Feedback Mechanism (ESFM). We apply the ECSM in the Cloud Security Experimental Platform (CSEP) which is an e-learning platform for exercising network security attacks and defenses and supports interactive teaching. As ESFM could capture user's action when they do either mouse or keyboard operations on the virtual machine, it will send the captured information to the CSEP server which in turn will presents appropriate steps for users to continue the security exercise. Our experiments showed that the overhead of ESFM is acceptable in the CSEP interactive learning environment and better than the traditional user state capture mechanisms, like Sikuli.

Keywords: Windows API Hooking, State Feedback, Cloud Security Experimental Platform

# 1. Introduction

With the dramatic development of Information Technology and Internet, the applications of personalized service are the customized services which use Information Technology to collect and analysis user's behaviors on the websites or systems, for example, Amazon.com can recommend products that are suitable for user, and Yahoo's front page can give users the shopping recommendations. According to the references collected, although the way of applying user's behaviors to applications is well developed, it is still lack the reorganization of user's comprehensive operations and behaviors. The purpose of this study is to provide a comprehensive status feedback mechanism, include two specific purposes: (1)based on Cloud Security Experimental