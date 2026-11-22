![](bbox=[0.32, 0.11, 0.64, 0.25])

FIGURE 9.2
Abstraction of a modern distributed-memory system with several CPUs and one memory module per node.

one MPI process per node that calls multithreaded [3,10] or CUDA [1,13] functions to fully exploit the compute capabilities of the existing CPUs and accelerators cards within each node.

The commands to compile and execute MPI programs may vary depending on the used implementation. For instance, OpenMPI uses the command mpic++ to compile code written in the C++ language. The command mpirun is used for the execution of our program together with the flag -np to specify the number of processes. The number of processes remains constant throughout the whole execution. Processes are mapped to different nodes as specified by the user in a configuration file. If any process fails, the whole application stops prematurely in an erroneous state.1 Next, you will learn the commands necessary to compile and execute an MPI Hello World program utilizing four processes in OpenMPI (assuming that we can access the compiled binaries through a network file system and thus do not need to manually copy them to all nodes).

```
mpic++ -o hello hello.cpp
mpirun -np 4 ./hello
```

In this chapter we present the main features of MPI, the most popular interface for parallel programming on compute clusters. Analogous to previous chapters, we start with a simple Hello World program in Section 9.2 in order to demonstrate the basic setup and explain the concept of a communicator. We continue by describing the routines to perform blocking and nonblocking point-to-point communication (send and receive) in Sections 9.3 and 9.4, respectively, using two variants of ping-pong communication patterns. Collective routines, used to communicate data among all the processes of one communicator, are introduced in an example counting the amount of primes during Section 9.5. Further examples of collective routines are used all around the chapter. Section 9.6 presents two versions of parallel Jacobi iteration using both non-overlapping and overlapped communication patterns in order to demonstrate performance improvements obtained by the latter technique. The last two sections deal with parallel algorithms for matrix multiplication. In Section 9.7 derived datatypes are used to facilitate the distribution and final gathering of the matrices. Moreover, complex communicators are introduced in Section 9.8 in order to implement the communication pattern of SUMMA.

1 Note, advanced techniques such as the checkpointing extension openmpi-checkpoint or the dmtcp tool can be deployed in order to allow the recovery from a fail-stop.