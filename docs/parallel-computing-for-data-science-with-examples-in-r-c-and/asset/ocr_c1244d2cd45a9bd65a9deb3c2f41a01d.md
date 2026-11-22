executed, exactly what we want. So, g() resumes execution, and its own local variables, such as t, are still available, as they are still on the stack, from the time g() itself had been called.

# 4.1.3 Non-Shared Memory Systems

In non-shared-memory systems, say a network of workstations on which we are running Rmpi or snow, each workstation has its own memory, and each one will then have its own location 200, completely independent of the locations 200 at the other workstations' memories. Note, though, that each workstation might be running multicore hardware, in which case we have a hybrid system.

Note too that we can still run message-passing software such as Rmpi and snow on a multicore machine (and indeed, did so in earlier chapters). But in this case we simply are not taking advantage of the shared memory. If we are using Rmpi, for instance, our several processes will not be threads, and virtual location 200 might map to 5208 on one core but 28888 on another.

# 4.2 Clarity of Shared-Memory Code

The shared-memory programming world view is considered by many in the parallel processing community to be one of the clearest forms of parallel programming. Let's see why.

Suppose for instance we wish to copy x to y. In a message-passing setting such as Rmpi, x and y might reside in processes at network nodes 2 and 5, say. The programmer might write code to run on process 2 like mpi. send( Robj( x, tag=0,dest=5 ) # send to worker 5

and write code

3Recall that we use snow to refer to the portion of R's parallel package that originated as a package named snow. 4You may recall that if we create a snow cluster using makeForkCluster(): our globals are initially shared among the workers, but changes made by the workers to the globals won't be shared. 5See Chandra, Rohit. (2001), Parallel Programming in OpenMP. Kluwer, pp.10ff (especially Table 1.1); and Hosseini, Matthias et al (2003), Experiences Using OpenMP Hardware Transactional Memory Software DSM on a PC Cluster, in OpenMP Shared Memory Parallel Programming: International Workshop on OpenMP Applications and Tools, Michael Voss (ed.), Springer, p.216.