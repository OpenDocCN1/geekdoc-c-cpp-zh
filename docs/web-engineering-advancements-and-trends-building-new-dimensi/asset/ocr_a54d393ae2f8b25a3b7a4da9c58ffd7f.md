committed services. So, TI can be defined as:

```
TI = CI * II where
0 <= CI <= 1, 0 <= II <= 1 (2)
```

Where, CI is the Capability Index, representing a value which is measure of the capability of the agent and II is the Intention Index, representing a value which is measure of the intention of the agent to deliver committed services.

**Capability** is the measure of both capacity and expertise of an agent. An agent can only perform for its committed goal, if it has ability to do so (Padgham & Lambrix, 2000). So, capability of an agent can be judged from its past performance towards the accepted tasks and with how much perfection these were performed. So, CI of an agent can be calculated as follows:

It is to be noted that the performance of an agent may vary depending on the type of task or problem it is handling. So, it will show different capability with different task-type. Consider that a task which is handled by an agent can be categorized into any one of n task-type categories. Also, the capability and perception-level of an agent can be judged based on these scenarios: task completed successfully within the committed parameters, task completed successfully but with some relaxed parameters, and task not completed. Each scenario will effect differently on the capability-measure of agent. These scenarios also show perfection-level of the agent.

So, with following parameters the capability index (CI_k) of an agent for a task-type T_k can be given by equation (3). Let CI_1, CI_2 ... CI_n be the capability indexes of an agent for task-types T_1, T_2 ... T_n respectively. N_c^k, N_cr^k, N_nc^k be the number of tasks completed successfully with committed parameters, completed successfully but with relaxed parameters, and not completed respectively, out of total N^k tasks of task-type T_k, where k = 1, 2 ... n. These parameters can be maintained in the ontological service profiles of agent. WC_c, WC_cr,

WC_NC be the capability-weights given to the tasks completed successfully, completed successfully but with relaxed parameters, and not completed respectively. Then, CI_k can be given as:

```
CI_k = (WC_c * N_c^k + WC_cr * N_cr^k - WC_nc * N_nc^k) / ((WC_c + WC_cr + WC_nc) * N^k)
```

And following relations should hold:

+   1. N^k = N_c^k + N_cr^k + N_nc^k
+   2. N^1 = N^2 = ... = N^n = 100 , as equation (3) will take percentage values for N_c^k, N_cr^k, N_nc^k out of total N^k tasks
+   3. 0 <= CI_k <= 1 , as eq. (3) has value normalized by (WC_c + WC_cr + WC_nc) * N^k
+   4. WC_c > WC_cr , this will cause greater weight in the capability calculation to the task which is completed successfully within committed parameters than the task completed successfully but with relaxed parameters
+   5. WC_nc > WC_c , as is clear from eq. (3) that WCNC is causing the negative effect on the capability of agent, but this relation will cause an extra penalty over the agent for not completing the committed task.
+   6. Values of WCC, WCCR, WCNC can be taken under any fixed range, but for uniformity, we can take it between 0 and 1.

Now, it is to be noted that from the view of SRA, all the task-types can not be given equal weights. Some task-types may be difficult to perform than the other ones. So, overall CI will be the weighted mean of individual capability indexes for all task-types. If WD_1, WD_2 ... WD_n be the difficulty weights (their value can be in any fixed range, but for uniformity, we can take it between 0 and 1) for task-types T_1, T_2 ... T_n respectively, then overall CI of an agent can be given by the weighted arithmetic mean of the capability indexes of agent for these task-type categories: