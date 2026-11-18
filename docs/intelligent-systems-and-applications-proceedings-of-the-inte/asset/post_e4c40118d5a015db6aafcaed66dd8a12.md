
## Green Computing: An SLA-based Energy-aware Methodology for Data Centers

Yao-Chung Chang\(^{1*}\), Sheng-Lung Peng\(^2\), Yi-Hsuan Liao\(^3\), Ruay-Shiung Chang\(^3\)
\(^1\)National Taitung University, Taitung, Taiwan
ycce@nttu.edu.tw
\(^2\)National Dong Hwa University, Hualien, Taiwan
slpeng@ndhu.edu.tw, m9921125@ems.ndhu.edu.tw
\(^3\)National Taipei University of Business, Taipei, Taiwan
rschang@ntub.edu.tw

**Abstract.** Cloud computing enables a pay-as-you-go model of utility-oriented services. It also enables the hosting of common applications for consumer and business use. However, the energy consumption, operational costs, and carbon emissions of data centers are very high. Therefore, a Green Cloud Computing solution is needed not only to reduce the energy consumption and environmental impact of cloud computing, but also to minimize operational costs. Conventional Green Cloud computing solutions reduce the performance of Cloud data center hosts. They may also incur penalties for Service-Level-Agreement (SLA) violations. This study therefore proposes a new framework for improving the energy efficiency of data centers by using efficient virtual machine allocation and selection mechanisms to reduce power consumption. A DVFS (Dynamic Voltage and Frequency Scaling) technique is also used to shorten host wakeup time. The proposed framework addresses the growing importance of SLA by decreasing total operational costs.

**Keywords:** Cloud Computing, Green Computing, Energy-aware, Dynamic Voltage and Frequency Scaling.

### 1 Introduction

Recently, the huge energy consumption of data centers has become a major concern because the popularity of cloud computing has increased the amount of resources and services operated in the cloud environment. A major challenge in cloud computing is efficiently managing energy consumption. The two major sources of energy consumption are the central processing unit layer and the data center layer. Improvements in processors now enable increased performance but consume huge amounts of energy. Although some hardware adjustment technology can improve energy efficiency, the high energy consumption of the processor is a continuing problem. While an excessive load rate results in high energy consumption, a low utilization results in inefficient computing resource use. In data centers, the problem of energy use increases with scale. That is, although a large number of physical servers increase in computing power and energy consumption, low utilization of servers reduces energy efficiency.

The SLA is increasingly important in the IT industry today. In recent years, the well-known QoS agreements have been used in the networking field to guarantee service quality for users. However, between the service providers and users, no service guarantee is provided. Therefore, the SLA enables providers to guarantee service quality for their users. This study proposes a new framework for reducing energy consumption by efficiently allocating VMs in servers to reduce the energy consumption of the servers. Both dynamic voltage and frequency scaling (DVFS) techniques are used to shorten the time required for the server to switch from a low-power state to a working state. The faster response to user requests increases the value of the rented services and simplifies compliance with the SLA. The objectives of the proposed methods are the following:
- to reduce energy consumption by servers in data centers;
- to shorten the time required by a server to switch from a low-power state to a working state;
- to reduce the occurrence of SLA violations.
In terms of the above considerations, the proposed method effectively reduces the total operational costs of data centers.

### 2 Related Work

The focus of this work was to develop an effective mechanism for efficiently allocating VMs to the server to achieve maximum energy savings. Current studies of energy consumption in data centers have focused on hardware or software technology. In terms of hardware, the simplest servers consist of processors, memory, and a hard disk. Energy-saving technologies such as DVFS [1-3] use the underlying hardware of the processor. Beloglazov et al. [4] reported two ways of saving energy by using a virtual machine manager. The Xen energy management system supports the P-state of the ACPI.

Gang et al. [5] implemented this mechanism in the cpufreq driver. In an earlier study, the author [6] reported the design of new server architecture, “Cooperative Expendable Micro-Slice Servers”, to reduce data center energy consumption. In terms of software, the general method of achieving energy savings is optimizing the allocation of the virtual machines or tasks to different machines [7,8]. In [9], the authors analyzed power consumed by switching, transmitting and storing data in public and private clouds. This work also focuses on these aspects of power consumption. The algorithms for this method can be divided into static allocation and dynamic allocation algorithms.

Studies of static allocation algorithms include Verma et al. [10], who proposed two new consolidation methods: Correlation Based Placement and Peak Clustering Based Placement. To classify servers into different areas according to workload and to minimize total cost [11-13], Verma et al. [14] proposed three dynamic allocation algorithms:
- power-minimizing placement algorithm;
- history-aware packing algorithm;
- migration cost-aware locally optimal placement algorithm.

Lee and Zomaya [15] proposed two energy-aware algorithms: ECTC and MaxUtil. The main difference in the algorithms is the cost function. For a given task, these heuristic algorithms check each resource and optimize the allocation of resources to the task. The cost function of ECTC calculates the energy required to perform the current task minus the minimum energy required to perform a task. If another task in this job must be executed simultaneously, then the energy consumed during the overlap in these tasks must be considered. The cost function MaxUtil is inferred from the average energy utilization while performing this task.

The above studies focused on minimizing the overall energy consumed by the system. However, few studies [16] have considered system wakeup time after hibernation. Another consideration is the large number of servers in the typical data center, which can result in a huge accumulated time.

### 3 System Framework

The proposed method can now be described in detail. The proposed energy-saving framework efficiently allocates VMs to servers to minimize their energy consumption. The DVFS technique is also used to improve the speed of response to user requests. To improve the performance of rental services, the proposed method minimizes SLA violations, the risk of incurring penalties, and the total costs of the cloud providers. By improving efficiency in allocating VMs on servers, the proposed algorithm achieves the goals of minimizing data center energy consumption and maximizing the server utilization rate. Finally, the algorithm contributes to the goal of Green Computing.

### 3.1 Parameter definition

This research was performed in a heterogeneous data center to simulate the different server types in the typical data center. Each server in the experiment has a different processor, memory, hard disk, bandwidth, etc. Of the many parameters considered in this paper, the most important is H_List = {H_1, H_2, H_3, ..., H_n-1, H_n}, which is the list of servers. The list of virtual machines V_List = {V_1, V_2, V_3, ..., V_n-1, V_n} indicates the virtual machines on each server. The next part defines the system power model P, which is represented as follows:

```
P(u) = r_idle * P_max + r_x * P_max * u_cpu (1)
```

where r_idle indicates the server energy consumption rate in an idle state. The r_x is the energy consumption rate when the server is performing tasks. An important variation is r_idle + r_x = 1 since the CPU utilization rate in an idle state differs for each server. The P_max represents the maximum energy consumed by the server. Power consumption by general servers in the data center is 200-500W. Therefore, the server energy consumption is set within this range in the experiments to obtain a realistic simulation. The u_cpu is the CPU utilization of the server when performing the tasks.

The function for calculating energy consumption of the system is
