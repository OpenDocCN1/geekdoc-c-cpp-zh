The script uses the time command to measure the overall execution time of the target program. Subsequently, the head and awk filters extract the measurement in seconds from the output of the time command.

All that is required is that the user passes the name of the executable and the name of the file for storing the results as parameters to the script, as in:

```
$ ./schedule_script.sh ./myProg timingResults.csv
```

Each scheduling option can be tested multiple times if required by nesting a third loop in the script for this purpose.

# 8.5 Task parallelism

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

# 8.5.1 The sections directive

The sections directive is a means for specifying to OpenMP a list of code blocks that are to be executed in parallel. The sections directive (as the for one) can appear as an element of a parallel region or in combination with a parallel pragma as a shortcut: