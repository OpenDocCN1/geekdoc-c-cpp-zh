+   > Termination conditions should not be changed once the loop has started.
+   > No break or return statement is allowed in the loop body.
+   > You can use a goto as long as the target is within the loop body.
+   > Loops cannot wrap around.
+   > Infinite loops are not allowed.

Load balancing is carried out automatically by the Cilk Plus run time. The `cilk_for` loop uses a divide-and-conquer strategy. The loops are repeatedly divided into chunks, until a minimum size, known as the _grain size_, is reached. Each chunk is then shared among the available workers.

You can influence the performance of the loop by changing the grain size and the number of workers.

# ## Grain Size

The grain size is used to control the maximum number of loops each chunk can contain. Normally, you do not need to be concerned about setting a value for the grain size; the Cilk Plus run time sets the value automatically. You can specify the grain size using the `cilk_grainsize` pragma:

```
#pragma cilk_grainsize = 1
```

Increasing the grain size reduces the overhead of parallelization, but can lead to poorer parallelism.

The default grain size will have a value between 8 and 512, and is calculated using the following formula:

Grain size = min (512, number-of-loops / (8 * number-of-workers))

# ## Number of Workers

You can set the number of workers using the environment variable `CILK_NWORKERS` or by using the Cilk Plus API command `__cilkrts()`. This command sets the number of workers to 20:

```
__cilkrts("nworkers", "20");
```

# ## Loop Control Variable

You can use different types, including your own custom types, for the loop control variable. Whatever type you use, it must have:

+   > A means of determining the loop range size
+   > An operator to work out the difference between two such variables
+   > An operator to increment or decrement the variable

For more information on this topic, refer to the Intel Composer XE online help.