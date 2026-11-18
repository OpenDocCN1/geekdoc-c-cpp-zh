In Figure 2, we can find out that a map task has two stages. Weight M1 for map function execution and weight M2 for reorder intermediate result, so called local reduce. Hadoop omit the local reduce stages because it's too short to taking it into counting. Therefore, the progress score for mapper tasks is:

```
PS_MT = key/value pairs have been processed / key/value pairs need to processed (1)
```

In reduce phase, a reduce task collect the intermediate data from other nodes at first (R1). Secondly, reorder the intermediate data and apply the reduce function on it (R2). Then, merge outputs into final outputs (R3). Due to the “same weight over the time” precondition, we calculate a reduce task’s progress score by:

```
PS_RT = 1/3 × ( finished stages + key/value pairs have been processed / key/value pairs need to processed ) (2)
```

In SAMR[5], weights of sub progress score: M1, M2, R1, R2 and R3 are tuned with Hadoop level historical data. Therefore, SAMR can has better prediction time to the end, and provide different queues for different types of tasks.

```
PS_MT = { M1 × SubPS if S = 0; M1 + M2 × SubPS if S = 1 } (3)

PS_RT = { R1 × SubPS if S = 0; R1 + R2 × SubPS if S = 1; R1 + R2 + R3 × SubPS if S = 2 } (4)
```

In LA Scheduler[6], the authors try to diagnose each worker nodes by checking their real-time system-level information, and then dispatch tasks to those workers who can reduce the job execution time.

![](bbox=[0.16, 0.59, 0.86, 0.71])

(a)Hadoop default (b) Longest Approximate Time to End

Fig. 1: Progress scoring in different scheduling algorithm

# 3 Proposed Approach

In introduction, we mentioned about Hadoop with the problem of misbehaved speculative execution in heterogeneous clusters. Then, introduce recent researches tries to improve the performance of running MapReduce applications over