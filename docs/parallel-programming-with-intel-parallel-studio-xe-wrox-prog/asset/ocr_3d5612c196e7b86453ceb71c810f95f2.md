Detecting false sharing is difficult, but it can be made easier with a tool such as VTune Amplifier XE, which enables you to carry out an architectural analysis of the running program. Chapter 12, “Event-Based Analysis with VTune Amplifier XE,” describes how to do this.

# Real Sharing

Real sharing is a variation on false sharing. The difference is that two threads share the same variable. Two cores that are constantly reading and writing to the same memory location will result in a similar cache-thrashing and will hurt performance.

# Speedup and Scalability

One of the challenges of parallel programming is to write programs that perform better as you run them on processors with an additional number of cores. Well-written parallel software should display improved performance as you increase the number of cores, and should be agnostic as to how many cores are available.

# Calculating Speedup

It is useful to be able to work out how fast a program will speed up if made parallel. The process is not difficult to understand but still worth spelling out.

# Speedup

The following code snippet contains three calls to the function work(). At run time the function will be called six times, four of the calls coming from within the for loop. If the for loop is made parallel — for example, by using Cilk Plus or OpenMP — the projected speedup and scalability can be worked out.

```
1: work(1);
2: for(int i = 0; i < 4; i++)
3: {
4:     work(i+2);
5: }
6: work(6);
```

Figure 1-7 shows the parallelism that might be achieved on a different number of cores.

If each call to work() consumes 500 steps, the serial execution of the code would take 3,000 steps — see row (p), column (a).

Column (b) of Figure 1-7 shows what would happen if the for loop were parallelized and run on a 2-core machine. The speedup would be 1.5, which is calculated by dividing the original number of steps by the new number of steps.

> Speedup = Original number of steps / new number of steps

> 3000 / 2000 = 1.5

In column (c), the number of cores is increased to 4, so the new speedup is 2.