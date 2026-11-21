
double A[K][L];
double B[L][M];
double C[K][M];
...
#pragma omp parallel for collapse(2)
for (int i = 0; i < K; i++)
    for (int j = 0; j < M; j++)
    {
        C[i][j] = 0;
        for (int k = 0; k < L; k++)
            C[i][j] += A[i][k] * B[k][j];
    }

where the `collapse` clause instructs OpenMP how many of the nested loops should be converted into a single one.

The question is, why should we want to do the collapse in the first place? Multiple reasons can justify such an action:

- The outer loop has too few iterations to balance the workload properly. Imagine that in our matrix multiplication code, we had K = 5, L = 1000, and M = 3000. Parallelizing the outer loop only would translate to having just five work items to give to our threads. How could we evenly distribute these to the eight threads that are the typical team size for quad-core hyperthreaded CPUs? The 15,000 work items that would be produced by the collapse are a different story though.

- It is possible that the execution cost of each loop iteration is different. Collapsed loops are easier to balance in that regard, especially with the clauses that we examine in the next section.

## 8.4.3 Scheduling

OpenMP can use a variety of ways to assign iterations to a team of threads in a parallel loop, the motivation being that an ad hoc, even split can yield poor performance if the execution cost of each iteration is not more or less the same.

In this section we explain how the available partitioning and scheduling schemes work. To assist in this effort, we will assume that the team is made up of p threads and that the total number of iterations, collapsed or otherwise, to be assigned is N. All schemes can have a parameter called chunk_size that determines how the partitioning is done:

- static: In this scheme, the loop is broken into groups of chunk_size iterations. If chunk_size is unspecified, it defaults to ceil(N/p), with the last group possibly being a bit smaller if N is not a multiple of p. The groups are assigned to the threads in a round-robin fashion, in the order of the thread number.

- dynamic: This scheme mimics the operation of a dynamic load balancer, where groups of size chunk_size are assigned to the threads on a first-come, first-served basis. A thread executes one group, then requests another, etc. If chunk_size is unspecified, it defaults to 1.

- guided: The dynamic scheme offers flexibility, but the coordination overhead associated with requesting a new group can deteriorate performance. The guided scheme tries to offset this overhead by using variable-sized groups that shrink over time to allow for load balancing. The group size given out at each new request is equal to the number of *unassigned* iterations divided by *p*. The chunk_size specifies a lower bound for the size of a group (the very last being an exception obviously). If chunk_size is unspecified, it defaults to 1. The group sizes can be determined by the formula

groupSize = min(remainingIter, max(chunk_size, ceil(remainingIter/p)))

Fig. 8.7 shows how these schemes work for a few example cases. The dynamic and guided schemes cannot be traced exactly, as the group assignment is taking place during runtime. The group sizes in the guided scheme are of particular interest, as they shrink exponentially until the chunk_size limit is reached. The gradually smaller groups serve to fill in gaps in thread utilization.

Upon specifying the scheduling scheme to OpenMP, a programmer has the additional option of setting it to auto, in which case the compiler and/or the OpenMP runtime decide on the best partitioning scheme from the above list.

The programmer can specify the desired scheduling using any of the following methods, going from the most generic to the most specific, the latter always having precedence over the former:

- The OMP_SCHEDULE environment variable. This should be set to a string adhering to the form: static | dynamic | guided | auto [, chunk_size ]. Such a setting potentially affects the execution of all OpenMP programs. For example:

```
export OMP_SCHEDULE="static 1" # in bash
export OMP_SCHEDULE="guided" # in BASH
setenv OMP_SCHEDULE "dynamic, 5" # in TCSH/CSH
```

- The omp_set_schedule function. The syntax is:

```
void omp_set_schedule(omp_sched_t kind, // Scheduling scheme (IN)
int chunk_size); // (IN)
```

The omp_sched_t is just an enumerated type, and the available symbolic constants for the first parameter are: omp_sched_static, omp_sched_dynamic, omp_sched_guided, and omp_sched_auto. For example:

```
omp_set_schedule(omp_sched_guided, 10);
#pragma omp parallel for
for (...)
```

In the absence of a schedule clause, this function sets the scheduling for all parallel loops that follow in a program.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_732_0.png)

FIGURE 8.7 Examples of resulting iteration partitioning and assignment based on the scheduling scheme for a 1000-iteration loop for load. We end up with 334 groups for static, 250 groups for dynamic, and 15 groups for guided scheduling, for the given chunk_size parameters. Only for the static scheme we have a priori knowledge of the iteration group assignment to threads.

- The schedule clause. This parallel for-exclusive clause accepts parameters in the form: schedule( static | dynamic | guided | auto | runtime [, chunk_size ]). The runtime option delegates the scheduling decision for the execution of the program, where a previous setting (e.g. via OMP_SCHEDULE) can be inspected for suggestions. This is exclusive to the schedule clause only. For example:

```
#pragma omp parallel for schedule( dynamic )
for (...)
```

A number of optional modifiers exist for the schedule clause parameters. One of them is examined in Section 8.8.

How can we use these options in a parallel loop? Which is the best schedule option? As long as the iterations do not differ substantially and unpredictably in execution cost, the static scheme is a safe option. For example, in the following code, the cost increases linearly as i increases:

```
#pragma omp parallel for schedule( static , 1 )
for(int i = 1; i <= N; i++)
{
    long sum = 0;
    for(int j = 1; j <= i; j++)
        sum += j;
}
```

but a cyclic distribution of iterations, as dictated by the chunk_size = 1 option, would assign to each thread more or less the same workload. If, on the other hand, there is no way to predict the cost of each iteration, the dynamic or the guided option would be more suitable. The guided option is preferable if the resulting number of groups is very high for the selected chunk_size or the per-iteration cost gradually increases as the loop progresses. For a guided schedule this means that the first – and largest – group is not overly costly in execution time, so that it causes an imbalance in thread workload.

Finally, if in doubt, a set of simple tests can reveal the ideal strategy. All one has to do is set:

```
#pragma omp parallel for schedule( runtime )
for( ... )
```

and time multiple executions of the program, each with a different OMP_SCHEDULE setting. A recompilation would not be required. The following BASH script could automate the whole process:

```
#! /bin/bash
# File to schedule_script.sh
for scheme in static dynamic guided
do
    for chunk in 1 2 4 8 16 32
    do
        export OMP_SCHEDULE="$scheme,$chunk"
        echo $OMP_SCHEDULE
        /usr/bin/time -o tmp.log -p $1 >/dev/null
        2>/dev/null ; head -n 1 tmp.log | gawk '{print $2}' >> $2
    done
done
```

6 If N is evenly divided by the number of threads p, then the master thread would perform N/p + N(N-p-1)/2 additions, and the (p - 1)-th child thread would perform N + N(N-p-1)/p additions. Thus the maximum imbalance would be N - N/p additions. So this clearly depends on the values of N and p.

The script uses the time command to measure the overall execution time of the target program. Subsequently, the head and awk filters extract the measurement in seconds from the output of the time command.

All that is required is that the user passes the name of the executable and the name of the file for storing the results as parameters to the script, as in:

```
$ ./schedule_script.sh ./myProg timingResults.csv
```

Each scheduling option can be tested multiple times if required by nesting a third loop in the script for this purpose.

## 8.5 Task parallelism

The parallel for directive can assist in the parallelization of a data parallel program, i.e., a program where concurrency is derived from processing disjoint subsets of data in parallel. Any data dependencies can spoil this recipe, and that is why we addressed this issue exclusively in Section 8.4.1. On the other hand, we have instances of programs where multiple actions can potentially take place at the same time, not necessarily involving a particular dataset. We call these programs functioning or task-parallel (see Section 2.3.1).

OpenMP can support this functionality via the parallel directive, but dedicated directives also exist to avoid having to introduce control logic similar to the following:

```
#pragma omp parallel
switch( omp_get_thread_num() )
{
    case 0:
    ...
}
```

into a program.

There is nothing particularly wrong about the above logic. It is perfectly legal and we have already employed something similar in our first two versions of the integration program in Section 8.3. The additional feature that the dedicated “tasking” work-sharing constructs offer, apart from a cleaner code structure, is that they decouple the task description from the task execution. OpenMP may execute the different tasks at different points in time, based on the availability of cores and their execution cost.

### 8.5.1 The sections directive

The sections directive is a means for specifying to OpenMP a list of code blocks that are to be executed in parallel. The sections directive (as the for one) can appear as an element of a parallel region or in combination with a parallel pragma as a shortcut:
