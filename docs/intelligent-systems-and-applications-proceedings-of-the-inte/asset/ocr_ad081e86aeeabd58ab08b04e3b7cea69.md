processor plus the utilization of the task larger than 1.0, this means that there is no feasible assignment. Otherwise, after the offline phase, each task will be assigned to a processor.

The system is load balanced if the total workload is evenly scatters among all the processors. In a DVS multiprocessor system, such the load balancing has the minimal energy consumption. Such an assignment is optimal. However, in a non-DVS multiprocessor, due to multiple deep sleep states, the load balancing can have a worse performance. Hence, we will use the BFD algorithm or FFD algorithm for this phase. In the next subsection, we will propose a strategy to switch the states of the processors for energy saving.

# 3.2 Online Phase: Job Execution

When the tasks execute on the system, a processor will have idle time if the total utilization of the tasks assigned to the processor is less than 1.0 or jobs complete early. The processor can enter a sleep state, e.g., SLEEP1,..., or SLEEP_s, when there is a long idle time. However, the state switching needs time overhead and energy overhead. Hence, frequent state switches should be avoided and the processor can stay on IDLE state if the idle time is too short. To save energy, we propose the Break-Even Time Based Power Management (BETPM) strategy to switch a processor to a proper sleep state based on the length of an idle time interval. The proposed BETPM strategy first computes the break-even time T_{be,j} for each sleep state SLEEP_j. T_{be,j} for SLEEP_j state cab be derived by the following formula:

P_i \cdot T_{be,j} = P_{s,j} \cdot (T_{be,j} - 2 \cdot (j-1) \cdot T_{sw} + T_{sd,1} - T_{wu,1}) + 2 \cdot (j-1) \cdot P_{sw} \cdot T_{sw} + P_{sd,1} \cdot T_{sd,1}
+ P_{wu,1} \cdot T_{wu,1}.

Besides, T_{be,j} must be larger than 2 \cdot (j-1) \cdot T_{sw} + T_{sd,1} + T_{wu,1}. Therefore,

T_{be,j} = \max \{ \frac{E - P_{s,j} \cdot (2 \cdot (j-1) \cdot T_{sw} + T_{sd,1} + T_{wu,1})}{P_i - P_{s,j}}, 2 \cdot (j-1) \cdot T_{sw} + T_{sd,1} + T_{wu,1} \}, (1)

where E = 2 \cdot (j-1) \cdot P_{sw} \cdot T_{sw} + P_{sd} \cdot T_{sd} + P_{wu} \cdot T_{wu}. At run-time, if an idle time interval is larger than the corresponding break-even time, then the state of a processor can be switched to a proper sleep state[8]. Let NAT denote the nearest arrival time of the next job. When a job in the ready queue for a processor is finished at time t and the queue has no other job, the nearest arrival time NAT of the next job can be obtained due to the characteristics of periodic tasks. The interval from t to NAT is the idle time for the processor. NAT can be derived by the formula: