![](bbox=[0.19, 0.08, 0.81, 0.25])

Figure 1.4: ccNUMA with cache coherent interconnect.

that are streams of instructions having access to shared and private data, as shown in Fig. 1.5.

![](bbox=[0.21, 0.405, 0.79, 0.625])

Figure 1.5: The threads' access to data.

The programmer can explicitly define data that are shared and data that are private. Private data can be accessed only by the thread owning these data. The flow of OpenMP computation is shown in Fig. 1.6. One thread, the master thread, runs continuously from the beginning to the end of the program execution. The worker threads are created for the duration of parallel regions and then are terminated.

When a programmer inserts a proper compiler directive, the system creates a team of worker threads and distributes workload among them. This operation point is called the fork. After forking, the program enters a parallel region where parallel processing is done. After all threads finish their work, the program worker threads cease to exist or are redeployed while the master thread continues its work. The event of returning to the master thread is called the join. The fork and join technique may look like a simple and easy way for parallelizing sequential codes, but the