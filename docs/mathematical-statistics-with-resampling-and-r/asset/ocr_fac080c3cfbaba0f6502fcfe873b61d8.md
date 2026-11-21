![](bbox=[0.11, 0.1, 0.89, 0.55])

FIGURE 3.4 Distribution of repair times for Verizon (ILEC) and competitor (CLEC) customers. Note that the Y-axis scales are different.

We use a one-sided test because the alternative of interest to the PUC is that the CLEC customers are receiving worse service (longer repair times) than the ILEC customers.

# R Note:

```
> tapply(Verizon$Time, Verizon$Group, mean)
CLEC   ILEC
16.50913 8.411611
```

We will create three vectors, one containing the times for all the customers, one with the times for just the ILEC customers, and one for just the CLEC customers.