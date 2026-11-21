The threadprivate clause is used outside a parallel construct, typically immediately after the declaration of the corresponding variables. A private clause only masks/hides global data, while a threadprivate clause creates a private-per-thread copy for each thread in a team.

+   linear: Used in loop directives to indicate that the listed variables have a linear relationship with the loop control variable. In terms of semantics, it is very similar to the private clause.

Its syntax is: linear ( list_variables : step ) with the optional step defaulting to one if omitted. The linear clause has a peculiar behavior based on the type of directive it is attached to. A number of examples are shown in Sections 8.4.1.1 and 8.8, but it should be noted that this clause has been deprecated since OpenMP 5.2.

OpenMP also offers a couple of clauses for data copying between threads:

+   copyin: Used in conjunction with the threadprivate clause to initialize the thread private copies of a team of threads, from the master thread's variables.

+   copyprivate: Used to broadcast the value of a private variable of a task (see Section 8.5 for what a task stands for) to the copies of other tasks that belong to the same parallel region. This clause is typically attached to a single construct, and the copy is performed at the end of the single's structured block and before the parallel region is complete.

The difference between copyin and copyprivate is that the former is used to make the copy at the very beginning of a construct, while the latter can make the copy at any point of a parallel region's execution.

For example, the following function could be executed by the master thread to read from the user and initialize the other threads' copies of x and y, after they begin execution:

```
float x, y;
#pragma omp threadprivate(x, y)

void init() {
#pragma omp single copyprivate(x,y)
{
scanf("%f %f", &x, &y);
}
}
```

Examples for the clauses we have not covered so far are reserved for subsequent sections.

# 8.4 Loop-level parallelism

In the examples of the previous section, we sampled the parallel for construct to derive a multi-threaded version of a sequential program with a handful of changes.