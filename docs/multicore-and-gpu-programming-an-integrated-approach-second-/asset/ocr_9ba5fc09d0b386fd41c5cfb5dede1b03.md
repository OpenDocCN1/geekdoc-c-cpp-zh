The directives that OpenMP incorporates for device operations support fall into two categories: work-sharing constructs and data managements constructs, as explained in the following sections.

# 8.9.1 Device work-sharing directives

The new set of directives are used in tandem with the ones covered so far in this chapter. The first one is the target directive:

```
```
#pragma omp target
structured_block
```
```

which migrates the structured block that follows and the *data required to run it* to a device. A new task is created for running the associated structured block by a single thread.

By default, the scalar data and pointers referenced in the structured block are treated as `firstprivate` (see Section 8.3.5), and the arrays are copied *to* the device before the start of the execution and *from* the device after the execution is complete. In the next section we examine how this behavior can be modified/fine-tuned.

Obviously a single thread executing the structured block would translate to a slowdown and not a speedup! A single thread cannot take advantage of the multiple streaming multiprocessors (SMs) in a CUDA device or the multiple compute units (CUs) in an OpenCL one. The solution is the introduction of another directive:

```
```
#pragma omp teams
structured_block
```
```

The `teams` directive creates a league/collection of teams/groups of threads. One thread from each team is initially assigned to run the associated structured block. The `teams` is equivalent to the `parallel` directive in the sense that all the initial threads execute the same block.

Each team of threads corresponds to a CUDA block or an OpenCL work group. So the league of teams corresponds to a CUDA grid or an OpenCL index space. All the threads that are initiated by `teams` and its nested directives are called the **contention group**. The official OpenMP definition for the term is “an initial thread and all its descendants.”

The size of the league and the size of the individual teams can be controlled with appropriate clauses:

+   - num_teams ( lower-bound: ] upper-bound ); If the optional lower-bound is missing, a fixed number of teams are created, equal to the upper-bound. Otherwise, the actual number of teams is implementation-specific and within the supplied boundary.
+   - thread_limit ( integer-expression ); Upper limit for the total number of threads in all the teams (not each team individually).

In general, explicit management of the `num_teams` and `thread_limit` clauses creates code that is not platform-agnostic and that will have a hard time delivering decent