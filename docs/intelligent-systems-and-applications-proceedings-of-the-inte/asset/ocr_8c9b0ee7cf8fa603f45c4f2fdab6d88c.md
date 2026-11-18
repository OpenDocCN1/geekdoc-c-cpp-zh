Lee and Zomaya [15] proposed two energy-aware algorithms: ECTC and MaxUtil. The main difference in the algorithms is the cost function. For a given task, these heuristic algorithms check each resource and optimize the allocation of resources to the task. The cost function of ECTC calculates the energy required to perform the current task minus the minimum energy required to perform a task. If another task in this job must be executed simultaneously, then the energy consumed during the overlap in these tasks must be considered. The cost function MaxUtil is inferred from the average energy utilization while performing this task.

The above studies focused on minimizing the overall energy consumed by the system. However, few studies [16] have considered system wakeup time after hibernation. Another consideration is the large number of servers in the typical data center, which can result in a huge accumulated time.

# 3 System Framework

The proposed method can now be described in detail. The proposed energy-saving framework efficiently allocates VMs to servers to minimize their energy consumption. The DVFS technique is also used to improve the speed of response to user requests. To improve the performance of rental services, the proposed method minimizes SLA violations, the risk of incurring penalties, and the total costs of the cloud providers. By improving efficiency in allocating VMs on servers, the proposed algorithm achieves the goals of minimizing data center energy consumption and maximizing the server utilization rate. Finally, the algorithm contributes to the goal of Green Computing.

# 3.1 Parameter definition

This research was performed in a heterogeneous data center to simulate the different server types in the typical data center. Each server in the experiment has a different processor, memory, hard disk, bandwidth, etc. Of the many parameters considered in this paper, the most important is H_List = {H_1, H_2, H_3, ..., H_n-1, H_n}, which is the list of servers. The list of virtual machines V_List = {V_1, V_2, V_3, ..., V_n-1, V_n} indicates the virtual machines on each server. The next part defines the system power model P, which is represented as follows:

```
P(u) = r_idle * P_max + r_x * P_max * u_cpu (1)
```

where r_idle indicates the server energy consumption rate in an idle state. The r_x is the energy consumption rate when the server is performing tasks. An important variation is r_idle + r_x = 1 since the CPU utilization rate in an idle state differs for each server. The P_max represents the maximum energy consumed by the server. Power consumption by general servers in the data center is 200-500W. Therefore, the server energy consumption is set within this range in the experiments to obtain a realistic simulation. The u_cpu is the CPU utilization of the server when performing the tasks.

The function for calculating energy consumption of the system is