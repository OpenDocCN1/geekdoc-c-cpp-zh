Finally, we would like to know how a parallel algorithm behaves with increased computational resources and/or problem sizes: does it scale?

In general, **scalability** is the ability of a (software or hardware) system to handle a growing amount of work efficiently. In the context of a parallel algorithm and/or platform, scalability translates to being able to (a) solve bigger problems and/or (b) incorporate more computing resources.

There are two metrics used to quantify scalability: strong scaling efficiency (related to (b)) and weak scaling efficiency (related to (a)).

**Strong scaling efficiency** is defined by the same equation as the generic efficiency defined in equation (1.2):

```
strong scaling efficiency (N) = \frac{t_{seq}}{N \cdot t_{par}}. (1.3)
```

It is a function of the number N of processors employed to solve the same problem as a single processor.

**Weak scaling efficiency** is again a function of the number N of processors employed, defined by

```
weak scaling efficiency (N) = \frac{t_{seq}}{t'_{par}}. (1.4)
```

where t'_{par} is the time to solve a problem that is N times bigger than the one the single machine is solving in time t_{seq}.

There are a number of issues with calculating scaling efficiency when GPU computing resources are involved: what is the value of N that should be used? GPUs typically have hundreds or thousands of cores but it would be awkward or just bad science to report as t_{seq} the time of executing on a single GPU core. If we choose to report as t_{seq} the time of execution of a single CPU core, are we justified to use the total number of GPU cores as N when calculating efficiency? Also, a GPU is a hosted device, i.e., it needs a CPU to perform I/O on its behalf. Does that CPU count? It is clear that efficiency can be calculated in many different ways under such circumstances. To avoid the controversy, we report only speedup figures in the case studies covered that involve heterogeneous platforms.

# 1.5 Predicting and measuring parallel program performance

Building a parallel application is substantially more challenging than its sequential equivalent. A programmer has to tackle coordination problems, such as proper access to shared resources, load balancing issues, i.e., dividing the workload among the available computing resources so as to minimize execution time, termination problems, i.e., halting the program in a coordinated fashion, and others.

Embarking on such an endeavor should be attempted only when the application can actually benefit from it by providing an accelerated problem solution. Development costs dictate that one cannot just implement multiple alternative designs and