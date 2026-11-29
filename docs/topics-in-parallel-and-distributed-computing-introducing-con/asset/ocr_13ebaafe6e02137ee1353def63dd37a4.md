![](bbox=[0.162, 0.115, 0.735, 0.235])

FIGURE 10.4
Distributed memory: every processor has its own memory and is connected to other processors through a network.

![](bbox=[0.275, 0.33, 0.665, 0.545])

FIGURE 10.5
The Stampede supercomputer at the Texas Advanced Supercomputing Center.

overhead that connects the cabinets. Accessing data over the network probably involves an operating system call and accessing the network card, both of which are slow operations.

# Distributed memory programming

By far the most popular way for programming distributed memory machines is by using the MPI library. This library adds functionality to another normal C or Fortran program for exchanging data with other processors. The name derives from the fact that the technical term for exchanging data between distributed memory nodes is message passing.

Let us explore how you would do programming with MPI. We start with the case that each processor stores the cells of a single line of the Life board, and that processor p stores line p. In that case, to update that line it needs the lines above and below it, which come from processors p - 1 and p + 1, respectively. In MPI terms, the processor needs to receive a message from each of these processors, containing the state of their line.