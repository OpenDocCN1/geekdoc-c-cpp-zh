![](bbox=[0.15, 0.12, 0.75, 0.31])

![](bbox=[0.15, 0.34, 0.75, 0.59])

# 1.4 Performance metrics

The motivation driving the multicore hardware and software efforts is the extraction of more performance: shorter execution time, bigger problems and datasets, etc. It is clear that an objective criterion or criteria are needed to be able to assess how effective or beneficial such efforts are.

At the very least, a parallel program should be able to beat in terms of execution time its sequential counterpart (but this is not something you can take to the bank every time). The improvement in execution time is typically expressed as the **speedup**, which is formally defined as the following ratio:

```
speedup = \frac{t_{seq}}{t_{par}}
```

where $t_{seq}$ is the execution time of the sequential program and $t_{par}$ is the execution time of the parallel program for solving the same instance of a problem.