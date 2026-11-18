
### 3.3 Finite State Machine Model

Next, we use a finite state machine (FSM) to represent the state transition of an avatar, as shown in Fig. 4. There are three states of players. If the original state of an avatar $a$ is State (I), which indicates that there was no any avatar in $a$'s AoI. In such situation, two possible events may occur. Event (a) means avatar $a$ is moving toward a hotspot $h$ and $a$'s speed is fast enough to reach hotspot $h$ within a time slot. In other words, $D_h$ is close to $|V_a| * t$, where $t$ is the period of a time slot. Event (a) transfers $a$'s state from State (I) into State(II). Otherwise, if this avatar forms a hotspot while traveling (Event (f)), $a$'s state will be transferred to State (III).

![](img/207b1156b3e1975e9436d1783250becc_2089_0.png)

Fig. 4. The state transition of avatars in DRP-HA.

If the original state of an avatar $a$ is State (II), it indicates that avatar $a$ may enter a hotspot $h$ within a time slot (Event (c)) and its state will be transferred to State (III), as shown in Fig. 5. Load Monitor, as shown in Fig. 1, will then calculate resource requirements based on the assumption that avatar $a$ is in hotspot $h$. If Event (b) occurs, which means avatar $a$ changes its direction, avatar $a$ will no longer reach any hotspot in the next time slot and $a$'s state will be transferred to State (I).

![](img/207b1156b3e1975e9436d1783250becc_2089_1.png)

Fig. 5. The situation of state (II).

If the original state of avatar a is State (III), it indicates that avatar a is in a hotspot h, and a can observe the actions produced by other avatars in h. If event (d) occurs, which means avatar a leaves the original hotspot h, but it still may reach a hotspot within a time slot, then a's state will be transferred to State (II). On the other hand, if it will not reach any hotspot (Event (e)), a's state will be transferred to State (I). We adopt these three states to determine the growth of members in hotspots. In the beginning of every time slot, we use the information we mentioned above to perform a state update procedure to decide whether the resizing VM scaling of this zone is necessary. The procedure of the proposed NN-Player+DRP+HA scheme is described as follow. First, NN Predictor outputs the number of avatars in the next time slot. Second, Load Monitor detects the moving speed of each avatar. For example, we detect the joining/leaving of avatars for each hotspot. Therefore, we can anticipate the percentages of interactions involving avatars and NPCs (Non-Player Characters) and the number of avatars and NPCs involving interactions for each hotspot h. Third, we use the Load Monitor to calculate a predicted load in the next timeslot. Finally we determine if the current number of allocated VMs is appropriate, in other words, if the allocated VMs meets the demand of the current workload of the gaming cloud, and the over-allocation rate is less than 100. Note that the maximum capacity of each VM is 100 over-allocation rate.

### 3.4 Load Model

To figure out the load caused by hotspots, we leverage the load model proposed by Nae et al. [5]. According to their work, interactions between players only affect CPU utilization; memory utilization and bandwidth utilization are only related to the number of players [5]. Therefore, in the proposed design, we focus on CPU utilization. The load model of CPU utilization which Nae et al. proposed is shown below [5]:

```
$Load_{cpu} = Load_{update} + Load_{interaction}$

\( = \frac{t_u}{t_{SAT}} \cdot (N + BE) + \left( \frac{t_u}{t_{SAT}} \cdot P_{ei} \cdot f(IC, IC) + \frac{t_u}{t_{SAT}} \cdot P_{ei} \cdot f(IC, BE) \right) \) (2)
```

where \( Load_{update} \) is the workload for proceeding state updates from the other machines and \( Load_{interaction} \) is the workload for computing the interaction between entities. In the above formula, \( N \) is the number of players connected to this game session, \( IC \) is the number of avatars that involve interactions, \( BE \) is the total number of moving bots or NPCs, \( t_u \) is the updating time for a single entity, \( t \) is the computing time for one interaction, \( t_{SAT} \) is the saturation threshold to evaluate CPU performance, and \( P_{ei} \) and \( P_{er} \) are the percentages of interactions involving avatars and NPCs, respectively. Note that \( f(x, y) \) is the formula to represent message numbers of each interaction class. For \( O(n^2) \) and \( O(n^2) \) class interactions, \( f(x, y) \) is \( x \cdot y \) and \( x^2 \cdot y \), respectively [5]. In our design, we assume that all the avatars and NPCs are involving the interactions occurring in each hotspot. \( IC_i \) is the number of in-hotspot-avatars for estimating the load of an individual hotspot h. The \( Load_{interaction} \) [5] can be reduced into the following formula for calculating the load of hotspot h:

```
\( Load_h = \frac{t_u}{t_{SAT}} \cdot \left( P_{ei} \cdot f(IC_h, IC_h) + P_{ei} \cdot f(IC_h, BE_h) \right) \) (3)
```

Therefore, the total load of a zone is the sum of load produced by each hotspot and updating operations of every VM and avatar which not involving any interactions. The following formula is used to estimate the total load of a zone.

```
Load_{GPU} = Load_{update} + Load_{interaction} = \frac{t_u}{t_{SAT}} \cdot (N + BE) + \sum_{h=1}^{H} Load_h \quad (4)
```

## 4 Evaluation Results

### 4.1 Experimental Setup

To evaluate our proposed approach, we collect avatar information from World of Warcraft (WoW), which is the most popular MMOG in these years. Table 1 shows the parameters used for simulation. The range of AoI is 50 yards and the avatar speed is 10 yards per minute. These are approximate values in WoW. For servers, we assume the capacity of a VM is 31 avatars [7], and VM startup time is 100 seconds, which is the startup time of a linux server in Amazon EC2 cloud [8]. The evaluation period is from 2013/4/22 15:43 to 2013/5/7 15:36. We use /combatlog command, which is a built-in command in WoW, to get the interaction information of avatars in a virtual world. Among all maps in WoW, we choose the Valley of the Four Winds to collect data, since player interactions within the map occur frequently.

Table 1. Simulation parameters.

| Parameter | Values |
|---|---|
| AoI Range | 50 yards |
| Avatar speed | 10 yards/min. |
| VM capacity | 31 Avatars [7] |
| VM startup time | 100 sec. [8] |
| Time slot | 5 min. |
| Interaction class | $O(n^2)$ |
| VM capacity | 31 avatars |
| Game data | From World of Warcraft (v.5.2.0) |
| Evaluation period | 2013/4/22 15:43 to 2013/5/7 15:36 |
| Evaluation map | Valley of the four winds |

### 4.2 Definition of Allocation Status

To evaluate the performance of our proposed scheme, we define a formula \(\alpha\) to determine the over/under allocation rate.

```
\(\alpha = n_{vm}^{(allo)} \times 100\% - \lambda_{usage},\quad (5)\)
```

if a >= 0, over-allocation
if a < 0, under-allocation
where n_vm^(allo) is the allocated number of VMs.
\(\lambda_{usage}\) is the actual usage of computing resources.

According to this formula, the allocation status is either over-allocation or under-allocation. We assume that the scale of a zone is adjusted according to supporting number of VMs in an MMOG cloud. Therefore, α will be between 0 and 100 if current allocated computing capability is sufficient to support this game zone, and the wasted computing resource is minimized. It is impossible to decrease the over-allocation rate by shutting down supporting VMs in this situation.

### 4.3 Experimental Results

Fig. 6, Fig. 7 and Fig. 8 are the experimental results of our experiments. The results of NN-Load are derived by using a neural network tool provided by MATLAB 7.11.0 (R2010b) to predict server load. The type of the neural network we choose is dynamic time series, which takes d past actual values and d past predicted results as inputs to predict the value in next timeslot. In the NN-Load experiment, since the length of a time slot is 5 minutes, we set d = 24, which means the inputs are the past actual CPU usages and the predicted CPU usages of past two hours, and the output is the predicted CPU usage in the next 5 minutes. The NN-Player+DRP experiment uses the same setting of the NN-Load experiment; its difference from the NN-Load experiment is that the inputs are 24 past actual values and 24 past predicted values of player number, and the output is the predicted player number in the next 5 minutes. The predicted number is a parameter for a load monitor to compute an estimated load.

![](img/207b1156b3e1975e9436d1783250becc_2092_0.png)

Fig. 6. Over-allocation rate comparison for three different approaches.

Fig. 6 is the over-allocation rate comparison for the three different approaches. This figure shows that NN-Load approach is more resource efficient, but the following two figures will show the shortcomings of NN-Load approach. Fig. 7 shows that our proposed scheme decreases the probability of under-allocation, and Fig. 8 shows the average over-allocation rate. The results of NN-Load shows that the neural network achieve good accuracy in predicting load. However, it has higher probability to under-allocate
