![](bbox=[0.15, 0.11, 0.85, 0.32])

FIGURE 6.1 Resource-allocation strategies.

# 6.3.1 Semi-Markov Decision Process (SMDP)-Based Resource Allocation in MCC

The cloud comprises several domains according to resources or locations. The steps to be followed for a dynamic selection of adjacent cloud domains are as follows:

+   Step 1: Receive a service request from the client.
+   Step 2: Decide whether a home domain can accommodate it or not.
+   Step 3: If the home domain can accommodate it, then accept the service request and allocate resources to it.
+   Step 4: If the home domain cannot accommodate it, then send an interdomain transfer request to the adjacent domain.
+   Step 5: Collect the decision from the adjacent interdomain. If at least one adjacent domain can accept it, then select the domain that can accommodate it and transfer the service to the selected adjacent domain. If the adjacent domain cannot accept it, then reject the service request.

When a service request comes to the cloud, the cloud controller transfers the request to the home cloud domain according to the user's location. Then, single or multiple virtual machines (VMs) are allocated to the users according to their requests. If the home domain is insufficient to fulfill the demand of the user request, then the request is transferred to other resourceful cloud domains. Managing cloud resources in different domains is a critical task. In Liang et al. [5], a service decision-making system, using SMDP (semi-Markov decision process) for interdomain service transferring computation loads to balance among multiple cloud domains, was proposed. It maximizes the rewards by minimizing the number of service rejections that degrade the users' satisfaction level significantly for both the cloud system and the users compared to the greedy approach [5].

According to the decision-making process algorithm, when a new mobile cloud service request arrives, the cloud controller checks for a few things such as expected system gains and expected system expenses, including the cost of occupying VMs during the computation period, the communication cost between the cloud and the mobile devices, and the