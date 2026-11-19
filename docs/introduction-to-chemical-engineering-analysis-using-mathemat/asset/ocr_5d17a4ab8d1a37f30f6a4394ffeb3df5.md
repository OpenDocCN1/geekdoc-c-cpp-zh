![](bbox=[0.22, 0.07, 0.79, 0.47])

In other instances, one reactant may be added continuously and the product accumulates at a rate that is proportional or equal to the rate of admission of the reactant. For example bio-reactors, are fed-batch systems, in that oxygen may be fed continuously to the microbial colony, and the substrate may also be added continuously or it may be charged at the beginning of the batch. Depending on what is to be achieved with any given reaction, the volume of solution within the fed-batch reactor may or may not change significantly.

Let's look at the case of more complex kinetics.

# Second order kinetics and negligible volume change

In some cases, the volume change may be negligible from the start to the finish of the batch. For example one reactant may be added in a very concentrated form to a solution of the second reactant ahead in the reactor. This can lead to a situation in which the volume of added reactant is quite small compared to that of the initial volume of solution, so that considering the overall volume to be constant leads only to a small error. The equations for this are:

```
dC_A[1] / dt = C_Af*q_A - k_AB*C_A[1]*C_B[1] / V
```