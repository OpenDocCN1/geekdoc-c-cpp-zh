If the kernel supports counting semaphores, the semaphore accumulates events that have not yet been processed. Note that more than one task can be waiting for an event to occur. In this case, the kernel signals the occurrence of the event either to

+   - the highest priority task waiting for the event to occur or
+   - the first task waiting for the event.

Depending on the application, more than one ISR or task can signal the occurrence of the event.

Two tasks can synchronize their activities by using two semaphores, as shown in Figure 2.14, which is called a _bilateral rendezvous_. A bilateral rendezvous is similar to a unilateral rendezvous, except both tasks must synchronize with one another before proceeding. A bilateral rendezvous cannot be performed between a task and an ISR because an ISR cannot wait on a semaphore. For example, two tasks are executing, as shown in Listing 2.10.

# Figure 2.14 Tasks synchronizing their activities.

![](bbox=[0.23, 0.34, 0.73, 0.52])

# Listing 2.10 Bilateral rendezvous.

```
Task1()
{
    for (;;) {
        Perform operation;
        Signal task #2;               (1)
        Wait for signal from task #2; (2)
        Continue operation;
    }
}

Task2()
{
    for (;;) {
        Perform operation;
        Signal task #1;               (3)
        Wait for signal from task #1; (4)
        Continue operation;
    }
}
```