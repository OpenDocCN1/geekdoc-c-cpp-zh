![](bbox=[0.15, 0.11, 0.82, 0.37])

# FIGURE 3-23: Enabling OpenMP in the compiler

![](bbox=[0.15, 0.42, 0.68, 0.52])

# FIGURE 3-24: Timings for the OpenMP parallelized program, initial stage

# Step 3: Debug and Check for Errors

An inspection of the threading errors using Intel Parallel Inspector shows the same data race problems occurring as revealed in the Cilk Plus example (refer to Figure 3-15). Reminder to limit the activity of the program and build a debug version. The solutions applied to eliminate the data races are similar but work subtly differently from those applied under Cilk Plus. As before, the data races break down into two types: those that can be solved by using private variables, and those that need to use reduction variables. OpenMP can handle both types, but it does so in a different way from Cilk Plus, by using clauses on its directives.

# Making the Shared Variables Private

You can fix the data races caused by variables sumx, sumy, and k by creating private variables for each thread by adding a private clause to the parallel pragma directive, as follows:

```
#pragma omp parallel for \
private( sumx, sumy, k )
```