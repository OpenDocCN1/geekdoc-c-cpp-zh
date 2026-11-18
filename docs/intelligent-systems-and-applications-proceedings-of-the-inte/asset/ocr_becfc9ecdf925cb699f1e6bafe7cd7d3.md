# Scheduling Moldable Jobs with Deadline in HPC-as-a-Service Software System

Kuo-Chan Huang Chun-Hao Hung Wei Hsieh

Department of Computer Science National Taichung University of Education No. 140, Min-Shen Road, Taichung, Taiwan

kchuang@mail.ntcu.edu.tw; 112436@yahoo.com.tw; pmrhappy@yahoo.com.tw

Abstract. As cloud computing emerges, software system has changed from standalone applications into service-based systems based on the Software as a Service (SaaS) model. Recently the concept of HPC as a Service (HPCaaS) was proposed to transform High-Performance Computing (HPC) facilities and applications into a more convenient and accessible service model. To achieve that goal, one inevitable issue of developing such kind of software systems is dealing with parallel job scheduling, taking Quality of Service (QoS) into consideration. This paper presents two new scheduling approaches for online moldable jobs with deadline, which differ in how they backfill the jobs in queue. In addition to traditional average turnaround time, the proposed approaches were evaluated and compared to previous approaches in terms of two other service-oriented performance metrics, including deadline miss rate and total profit, with a series of simulation experiments. The experimental results indicate that the new approaches outperform previous methods significantly in different performance metrics.

Keywords: moldable job scheduling, HPC as a service, processor allocation

# 1 Introduction

High performance computing (HPC) has long been a very important field for solving large-scale and complex scientific and engineering problems. However, accessing and running applications on HPC systems remains tedious, limiting wider adoption and user population. As cloud computing 2 emerges, which emphasizes easier and efficient access to IT infrastructure, recently the concept of HPC as a Service (HPCaaS) 1 was proposed to transform HPC facilities and applications into a more convenient and accessible service model.

To achieve that goal, one inevitable work is to develop advanced job scheduling approaches for various types of HPCaaS jobs and take Quality of Service (QoS) into consideration when scheduling those jobs. Traditionally, HPC systems usually deal