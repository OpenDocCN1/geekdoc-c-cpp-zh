(continued)

```
    exit(0) ;
}
for (myid = 0; myid < NUMROCS; ++myid)
    wait(0) ;
    /* code to output c goes here */
return 0;
}

void multiply(int myid){
    int i, j, k;
    for (i = myid; i < SIZE; i+= NUMROCS)
        for (j = 0; j < SIZE; ++j){
            c[i][j] = 0;
            for (k = 0; k < SIZE; ++k)
                c[i][j] += a[i][k] * b[k][j];
        }
}
```

Figure 13.5 Sample C code for the fork construct

# ## 13.3 Threads

As we have noted, threads can be an efficient mechanism for fine- or medium-grained parallelism in the shared memory model. Since Java has a widely used thread implementation, we shall study the thread implementation in Java in some detail here, as a good illustration of the principles we have discussed so far. In particular, we will describe process creation, destruction, synchronization, and mutual exclusion in Java, and illustrate these facilities with a variation of the bounded buffer problem.

# ### 13.3.1 Threads in Java

Threads are built into the Java language, in that the Thread class is part of the java.lang package, and the reserved word synchronize is used to establish mutual exclusion for threads. A Java thread is created by instantiating a Thread object and by defining a run method that will be executed when the thread starts. This can be done in two ways, either by extending Thread through inheritance and overriding the (empty) Thread.run method,

Actually, Java offers two thread packages, called green threads and native threads. Green threads (the default) do not use mechanisms provided by the underlying operating system, but all parallelism is managed by the Java Virtual Machine itself. Native threads, on the other hand, use special features of the underlying operating system, and may, therefore, operate more efficiently by taking advantage of system features, including hardware parallelism. Green threads are necessary if threads are to operate securely across an Internet connection.