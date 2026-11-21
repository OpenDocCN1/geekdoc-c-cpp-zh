
power consumption of the mobile devices. If resources are available and all the conditions are satisfied, then the home domain accepts the service request. Otherwise, it sends the interdomain transfer request to an adjacent cloud domain. If the domain accepts the request, then it will allocate the resources; otherwise, the service request will be simply rejected and the user has to run the task on the device itself.

## 6.3.1.1 System Model of Cloud

An MCC is a system composed of different cloud domains. Each domain consists of different resources such as storage, processing unit, and memory. Suppose one cloud domain has n VM resources and one service occupies n VMs. Here, \(n \in [1, 2, 3, ..., N]\) where \(n \le N\). A new service request and an interdomain service request to the cloud domain both follow Poisson distribution with means \(\gamma_{nwc}\) and \(\gamma_{int}\). The computation rate of one VM is \(\sigma\). So the computation time of n VMs is 1/\(\mu_{ns}\).

## 6.3.1.2 System States of Cloud

The number of served service requests allocated to n VMs is serv_v. So, the total number of occupied VMs in a single cloud domain will be \(\sum_{n}^{n} (serv_v * n)\). The arrivals of a new service request and an interdomain service request are \(\lambda_{nwc}\) and \(\lambda_{int}\). After the completion of a service and the release of VMs, the VMs in the cloud domain need to be updated. Departure of a service is \(D_v\). So, any event \(ev\) will be described as \(ev \in E[\lambda_{nwc}, \lambda_{int}, D_v, D_v, ... D_v]\). Finally, the system state \(St\) will be composed of current services with a number of occupied VMs and events. Events may be arrival or departure denoted by

\(St = [\overline{serv_v}, ev]\) (6.1)

where \(\overline{serv_v} = \{serv_{v_1}, serv_{v_2}, ..., serv_{v_N}\}\).

## 6.3.1.3 Actions of Cloud

There may be three kinds of actions according to a received request: accept, transfer, and reject, denoted by

\(ac(serv) = n\) (6.2)

where
\(n \in \{1, 2, ... N\}\)
\(ac(n) = 0\)
\(ac(n) = -1\)

When a service is completed and it departs from the cloud domain, only the available VM list will be updated.

## 6.3.1.4 Dropping Probability

Dropping probability is the probability of rejecting incoming requests, which may be a new request or an interdomain request. So, there are two kinds of dropping probability.

When both the home cloud domain and the adjacent cloud domain cannot handle the requests, they reject the request and the task is forced to run on the client device. The dropping probability for a new service request is denoted by

\( P_{new0} = \frac{\sum_{s \in \{S_{new} | A_{new}=0\}} \tau_{(S_{new}, A_{new})}}{\sum_{r=-2, r \neq -1} \left( \sum_{s \in \{S_{new} | A_{new}=r\}} \tau_{(S_{new}, A_{new})} \right)} \) (6.3)

The dropping probability for an interdomain service transfer request is denoted by

\( P_{int0} = \frac{\sum_{s \in \{S_{int} | A_{int}=0\}} \tau_{(S_{int}, A_{int})}}{\sum_{r=-2, r \neq -1} \left( \sum_{s \in \{S_{int} | A_{int}=r\}} \tau_{(S_{int}, A_{int})} \right)} \) (6.4)

where \( r \in \{1, 2, ..., N\} \) but \( r \neq n \) and \( \tau_{(S_{new}, A_{new})} \), \( \tau_{(S_{int}, A_{int})} \) are the probabilities of state according to a new service request and an interdomain service request.

## 6.3.1.5 Comparison of SMDP with Greedy Approach

A comparison between SMDP and the greedy scheme is presented in Figures 6.2 and 6.3. The greedy algorithm always looks for the next best choice. It never backtracks to a past choice and never looks ahead if the choice has a negative impact. In the greedy approach, the cloud system allocates as many VMs to any service request. Whereas in SMDP, VMs are allocated after checking the expected system gains and expenses. So, when the number

![](img/d3b5170e189cada47beca3ef7379bd74_171_0.png)

FIGURE 6.2 Comparison of SMDP and greedy approach on dropping probability for interdomain transfer request.

![](img/d3b5170e189cada47beca3ef7379bd74_172_0.png)

FIGURE 6.3 Comparison of SMDP and greedy approach on dropping probability for new service request.

of new service requests and interdomain service transfer requests increases, the dropping probability increases in the greedy approach. In SMDP, the service rejection is decreased by 20% than in the greedy approach.

## 6.3.2 Task Scheduling Using Activity-Based Costing Algorithm

Task scheduling in an MCC environment is a very important issue. Here, the tasks are the offloaded jobs from mobile devices. Task scheduling is the process where offloaded tasks are mapped into the available resources in the cloud according to the requirements and characteristics of the tasks. Sing and Ahmed [6] have used the activity-based costing (ABC) algorithm to make task scheduling optimal.

## 6.3.2.1 Activity-Based Costing Algorithm

The ABC algorithm has a parent-child relationship structure, almost like a tree structure. The tree structure of the activity-based algorithm is shown in Figure 6.4. Every task has a specific arrival time. According to the arrival time of the tasks, they are stored in one parent queue. After checking the requested resource and data for the task, it is stored in two different queues: available queue and partially available queue. Tasks may have dependency or may be independent. According to the dependency of the tasks, they are stored in different queues. Then, the tasks are stored in different category-based queues if they need data resources from other data centers. After the category queue, there are again three queues based on the priority of the tasks: high, medium, and low. Priorities are measured based on a few factors such as completing time, resources, space needed, and profit.

![](img/d3b5170e189cada47beca3ef7379bd74_173_0.png)

FIGURE 6.4 Activity-based algorithm for task scheduling.

The priority of the tasks is calculated as [6]

$$ K_i = \frac{\sum_{j=0}^n (T_{i,j} + S_{i,j} + C_{i,j})}{P_i} $$ (6.5)

- where
- $K_i$ is the priority of the $i$th task
- $T_{i,j}$ is the time required to complete the $j$th activity of the $i$th task
- $S_{i,j}$ is the space needed to operate the $j$th activity of the $i$th task
- $C_{i,j}$ is the cost of the $j$th activity in terms of resources of the $i$th task
- $P_i$ is the profit by completing the $i$th task
- $n$ is the total number of activities of the $i$th task

After measuring the priorities of the different tasks, they are assigned to the high, medium, and lower priority queues. When the high-priority tasks get resources and are executed, then tasks from the medium queues are shifted to the high-priority queue.

## Algorithm 6.1 Activity-Based Costing

- 1. Begin
- 2. for all task do
- 3. Store in a queue parent
- 4. end for
- 5. for every $i$th task do
- 6. Check if all the resource available or not
- 7. if yes
- 8. move to queue available
- 9. else
- 10. move to the queue partially available
- 11. end for
- 12. for all tasks at queue available do
- 13. Check if independent
- 14. if yes
- 15. move to queue independent
- 16. else
- 17. move to the queue dependent
- 18. end for
- 19. for all task at queue
- 20. Calculate priority K_i
- 21. end for
- 22. for every K, do
- 23. Put task in appropriate priority queue high, mid and low
- 24. end for
- 25. compare priorities, select task with highest priority for execution
- 26. while system is running task do
- 27. Check if new task is available
- 28. if yes
- 29. Calculate priority and place at appropriate queue
- 30. else continue
- 31. end if
- 32. Scan queues to modify priorities
- 33. if queues are not empty
- 34. Select new task for highest priorities
- 35. else
- 36. wait for new task to arrive
- 37. end if
- 38. end while
- 39. End

## 6.3.2.2 Performance of ABC Algorithm

The ABC algorithm is efficient in both execution cost and task completion time. Sing and Ahmed [6] have done a comparison with the greedy approach of resource allocation and have proved that the ABC algorithm performs better when the number of cloudlets [7] increases.

The comparison of these two approaches in terms of execution cost is shown in Figure 6.5 and experimental data are given in Table 6.1.

The comparison of the ABC algorithm and greedy approach in terms of task completion times is shown in Figure 6.6, and experimental data are given in Table 6.2.

## 6.3.3 Resource Allocation Using Middleware

In MCC, the resource-hungry part of the mobile device is offloaded to the cloud for a better execution environment. These types of applications are called cloud-assistive mobile application or CAM-app. Ferber et al. [8] have proposed a middleware for the allocation of
