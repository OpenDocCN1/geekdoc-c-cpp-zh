previously described for the CRAY-1 is the provision of system routines to allow the multiple cpus to cooperate in the solution of a single user problem. This facility is called multi-tasking on the CRAY X-MP and concerns provision for synchronising the operation of the multiple cpus. In other computing systems, these may be called provisions for parallel, mimd or multi-instruction programming, or for multiprocessing. CRAY reserve the term multi-tasking for parallel programming at the subroutine level, in which the unit of work that is handed for execution to a cpu is a subroutine, and preferably a large one. Such a unit is called a task. The software provides three basic facilities: first for initiating and waiting for such tasks (the fork/join or TASKS software), secondly for protecting critical sections of code that must be executed by only one cpu at a time (the LOCKS software), and thirdly for synchronising sequences of events occurring in different tasks (the EVENTS software). All facilities are invoked by calls to FORTRAN routines in the standard multi-tasking library.

A task is defined in the normal way as a subroutine and is initiated by

```
CALL TSKSTART (taskid, name, list)
```

where taskid is the name of a three-element integer array identifying the task, name is the name of the subroutine, and list is a list of any arguments to the subroutine. A call to TSKSTART defines a new logical cpu which has a one-to-one correspondence with the task and puts it into a queue for execution. The actual physical cpu which executes the task is chosen by the multi-tasking software, and is not within the gift of the programmer. This has the advantage that multi-tasking programs written for a CRAY X-MP do not have to be aware of the number of cpus available, and therefore will execute without change on a one-, two- or four-CPU model.

A multi-tasking program will always have a control program, which will make one or more CALLS to TSKSTART at a point in the program where time can be saved by giving independent pieces of work to other cpus. Such a point is called a fork in the program. The companion facility is

```
CALL TSKWAIT (taskid)
```

which makes the control program wait until the task identified by taskid has finished. If this is done for all the tasks that were initiated, one has produced a join in the program (or synchronisation point) which cannot be passed until all the parallel streams of instructions in the separate tasks have finished.

Very often the tasks that are initiated at a fork in the program are quite independent and require no intertask communication during their execution. Defining independent tasks is the clearest method of programming, and leads