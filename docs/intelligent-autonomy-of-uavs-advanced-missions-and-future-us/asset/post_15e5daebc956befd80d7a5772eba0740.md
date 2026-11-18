
driven application system principles are applied to the framework so that it can adapt to the changing nature of the environment and the missions. In the framework, a central controller is responsible for assigning tasks in a mission to different UAVs based on its latest knowledge about the swarm. Upon receiving the task assignment, the UAV tries to schedule the new task into its local task queue in order to minimize total task completion cost. Since the central controller does not have real time information about the swarm, it incorporates the status information sent from the swarm and utilizes this information to update its swarm model for future task assignments. To evaluate the proposed framework, a prototype simulation framework is implemented in [90]. The swarm is capable of carrying out multiple missions, as well as accepting new missions on the fly.

### Problem 51

Given a swarm S, either with or without existing missions, and a new mission MS, the problem is how to schedule the mission onto the swarm so that the total mission cost is minimized.

A mission consists of multiple tasks. A task can be finished by any UAV. The scheduling process produces a mapping, or an assignment, M, from the set of tasks T to the set of UAVs, S. The mapping specifies which task is assigned to which UAV. The mission cost is the sum of all its tasks' costs. The cost of a task can be different for different types of tasks. Generally, it consists of the traveling cost and the task completion cost. To solve this problem, a hybrid approach can be employed which combines global task assignment and local task scheduling. Two types of agents are used. One is the swarm control agent (SCA), and the other is the UAV agent. A swarm operation environment includes a single SCA and multiple UAVs. The SCA is the interface between the human operator and the swarm, it usually runs in the ground station and its design objective is to decompose a newly arrived mission into multiple tasks, assign those tasks to UAVs, and monitor the status of the swarm and missions. On the other hand, a UAV agent represents an operational UAV in the swarm which is capable of completing different tasks. Agents communicate with each other through messages. These messages either require the recipient to take an action, or contain the latest information about the sender.

Let S = {v1, v2, ..., vn} denote a multi-UAV system, and n = |S| denote the number of UAVs in the team. The number of UAVs is a constant number during run-time. A UAV has the following properties:

- 1. Speed, currently constant speed is assumed. But different UAVs can have different speeds;
- 2. Maximum capacity, a UAV's capacity is power source to sustain the UAV's flight, such as fuel or battery.

During a swarm's mission execution, for any given time t, each UAV has a state, defined as Xi(t). A state contains the following information:

- 1. Current position of the UAV. All UAVs fly on the same altitude, so the current position contains x and y coordinates;
- 2. Current heading of the UAV;
- 3. Residual capacity;
- 4. Measured capacity consumption rate, this value, along with the UAV's max capacity, determines how long the UAV can stay in the operation area before having to return to base. This measurement changes over-time;
- 5. A list of tasks assigned to this UAV could be empty. Here all UAVs are homogeneous, that is, a UAV can take over any task.

A team's state consists of two parts. One is the collection of its UAVs' states, the other is a collection of mission states for all missions scheduled on the team [90]. A mission consists of one or more tasks specifying the detailed steps of the mission. If each task is considered as a node, and the dependency relationship between two tasks as a directed edge, then a mission can be represented by a directed acyclic graph. After a mission is scheduled on a team, there is a state associated with it for any given time t. A mission's state is a 3-tuple MS = {C, P, W} where C is the set of completed tasks, P is the set of tasks that are in progress, and W is the set of tasks that are waiting to be finished. A mission is considered completed when P = W = ∅, and C = T. Since tasks in a mission have dependencies among each other, they cannot be all assigned at the same time. So the swarm control agent needs to decide which tasks are ready to be assigned.

### Definition 52

A **ready task** is the one that does not have any predecessor tasks or all of its predecessors have been finished. As a task is completed, other tasks that are dependent on it may become ready.

The swarm control agent monitors the status of each mission and assigns tasks to UAVs as they become ready. For each ready task, the swarm control agent selects the assignment target UAV by the following steps:

- 1. Calculate, for each UAV, the cost of finishing the task. The swarm control agent will use its latest knowledge about the swarm to estimate the cost of finishing it. This cost is different for different UAVs, because UAVs are on different locations and may or may not have existing tasks. There are two situations:
  - (a) The UAV does not have scheduled tasks. In this situation, the cost is the traveling cost from UAV's current location to task location plus the task's completion cost. The capacity used for comparison is the UAV's current residual capacity;
  - (b) There are scheduled tasks on the UAV already. In this case, the estimated final location and estimated final residual capacity values are used to calculate the task cost.
- 2. Sort the calculated costs and choose the UAV with the smallest cost value as the candidate for the task.

The task assignment gives a task to a UAV, but it does not specify how this task should be scheduled on the UAV. The swarm control agent does not specify whether the new task should be executed immediately or after all existing tasks are completed. The UAV controls this decision. There are several possible scheduling policies:

- 1. First come first serve (FCFS): the new task will be executed after all earlier tasks are completed;
- 2. Insertion based policy: if there are no scheduled tasks on the UAV, the new task will start execution immediately. Otherwise, the UAV will schedule the new task.
- 3. Routing problem: the scheduling problem can also be modeled as a routing problem.
- 4. Adaptive policy: this policy simply uses all the other policies to calculate task costs and pick the policy that produces the minimum cost each time the UAV needs to perform a task scheduling.

The pseudo-code given in algorithm 1 is to create a schedule which is driven to use the available resources in the following manners, which in general leads to a time-efficient characteristic [53]:

- 1. Balanced: task assignment towards earliest available UAV, which indicates its relative idleness compared to other UAVs.
- 2. Safe
  - (a) no multiple UAVs are allowed to occupy a position simultaneously,
  - (b) task execution following precedence.
- 3. Early
  - (a) recharge station which eventually delivers a recharged UAV to its next destination early is chosen,
  - (b) short makespan for the whole task completion.

The input to this algorithm is sequence of tasks (sequence), list of UAVs (uavs), while the output is sequence of tasks on UAVs (schedule). UAV swarms have high redundancy and are comprised of relatively simple UAVs compared to the complexity of the task at hand. Furthermore, they

## Algorithm 1 Earliest available time algorithm

- 1. Position availability
- 2. For each task in sequence do
  - (a) An abstraction of task is broken down into possible flights and other actions which involves start and end position.
  - (b) Task is checked for existing preceding task. If preceding tasks exist, the last completion time-stamp for the task is kept.
- 3. For each uav in uavs do (UAV ready time is saved, task-occupancy of each UAV is checked)
  - (a) UAV must have enough battery level to at least fly to the nearest recharge station.
  - (b) If UAV does not have enough battery to go to recharge station after executing a task, then UAV needs to go to the nearest recharge station.
  - (c) Overall availability check: incorporating this task availability and UAV availability check, the start timestamp of the respective task is calculated.

use distributed control with the use of local rules and local communication. These characteristics of UAV swarms make them highly robust, scalable and flexible. Three main advantages exist: scalability, flexibility and robustness:

- 1. **Scalability** is defined as the ability of a swarm UAV system to operate with larger or smaller numbers of individuals without impacting performance considerably. The use of local sensing and communication is the main reason for scalability in swarm UAV systems.
- 2. **Flexibility** refers to the ability of a swarm UAV system to adapt to new, different, or changing requirements of the environment. When the problem changes, the system has to be flexible enough to promptly respond to the new problem. In swarms, flexibility is promoted by redundancy, simplicity of the behaviors and mechanisms such as task allocation and stochasticity.
- 3. **Robustness** can be defined as the degree to which a system can continue to function in the presence of partial failures or other abnormal conditions. Swarm UAV systems are more reliable due to high redundancy. Any individual is expendable as others can compensate for their loss. Due to their simple and minimalist design, the individual UAVs are less prone to failures. Because of decentralized control with either no leaders or intermittent-replaceable leaders, losing an individual UAV or even a group of them will not drastically affect the overall operation of the swarm. Furthermore, the distributed sensing makes the system less susceptible to noise.
