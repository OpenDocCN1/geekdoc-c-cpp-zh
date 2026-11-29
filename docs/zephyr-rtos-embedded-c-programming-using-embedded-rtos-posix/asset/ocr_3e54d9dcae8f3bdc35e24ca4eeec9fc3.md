```
...
/* do whatever processing is now needed */
...
}
}
```

# # Basic Multithreading Scenarios

A nontrivial aspect of design and analysis of more complex embedded system applications is working out how to “divide up” the work to be done across multiple threads, how to synchronize and interleave thread execution, and how to exchange information between threads. A related problem is how to trace and analyze application thread execution as part of application tuning and troubleshooting.

Figure 4-6 shows a possible design for an insulin infusion pump application, which is a good example of a more advanced IoT medical application.

![](bbox=[0.09, 0.54, 0.86, 0.8])

**Figure 4-6.** An example application for which a multithreaded design is appropriate