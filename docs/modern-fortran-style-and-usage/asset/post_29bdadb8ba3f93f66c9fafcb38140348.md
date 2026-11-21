
If, for example, 50 percent (P = 0.5) of the calculations are parallelizable, the maximum possible speedup with an infinite number of processors is twice the serial speed. On a machine with, say, sixteen processors (Np = 16), the expected speedup would be:
= 1/((1 – 0.5) + 0.5/16)
= 1/(0.5 + 0.031)
= 1.89

Likewise, if 95 percent of the time spent in computations can be done in parallel, the maximum is twenty times the serial speed. The estimated speedup with sixteen processors becomes:
= 1/((1 – 0.95) + 0.95/16)
= 1/(0.05 + 0.059)
= 9.14

Clearly, as the number of processors increases, the scalar term becomes dominant. This indicates that a large percentage of the computations must be parallelizable in order to effectively utilize large numbers of processors.

Amdahl's Law, as originally devised, ignores an important problem in parallel processing, communications overhead. Communications overhead comprises two major components: synchronization overhead, the overhead to keep the processors working in unison on one another; and data motion, or data communications, overhead, the overhead caused when one parallel task needs access to data associated with a different task.

Depending on the parallel processing model and the actual hardware in use, communications overhead can cause degradations to the expected speedups calculated from Amdahl's Law. When evaluating a computation, it is important to know how the communications scale with the size of the problem and with the number of parallel tasks. For example, with so-called 'embarrassingly parallel' problems, communications might be limited to distributing a small amount of initial input data and, as a result, the communications overhead may scale along with the number of processors. In this case, communications may not be an issue.

An alternative example might be a case where data objects are distributed across processing threads, as with a weather model that divides the processes along boundaries of latitude and longitude. Boundary information between neighbors must be communicated. So, as the size of the problem increases, relatively more communication will be needed.

Finally, in some cases, parallel computations have been known to exhibit "super-linear" speedup. These are cases where a computation involving a distributed object runs faster than expected on a larger number of processors than the increase in processor count alone would explain. Typically, the reason is that as the number of processors increases, and the problem size is held constant, the individual portions of the distributed objects begin to fit better within the various levels of memory caching hierarchy (see Rule 97 and Reference [51]).

## 159. Determine the hardware configuration on which the application will run.

A common classification of parallel architectures (see Reference [51]) divides them into four categories, three of which apply to our discussion:

### Single Instruction, Single Data (SISD)

This is what is referred to as the classic von Neumann model of a program with a single stream of instructions processing a single stream of data.

### Single Instruction, Multiple Data (SIMD)

In SIMD computing, a single program is run, with parallel instructions “fanned out” to the various parallel computing elements. This architecture carries out a single instruction on multiple pieces of data. It is usually the compiler that parallelizes the code. Many of the Fortran data parallel capabilities are SIMD (see Section 12.2.1).

### Multiple Instruction, Multiple Data (MIMD)

In MIMD computing, there may be either multiple threads of control executing within a single program, or multiple programs executing concurrently. Most modern parallel architectures fall into this category. Each processing unit processes its own stream of instructions on its own data.

Before continuing, we introduce two terms used in parallel computing: The first is a Processing Environment (PE). This is a hardware term for a combination of a processor, its memory, communications interface, and possibly I/O devices.

The second term is the thread, which is a software term used when there are multiple processors running within a single program image, but not necessarily in lockstep with each other as in SIMD code.

The final category, MIMD, can be further divided into shared memory and distributed memory architectures. There are also hybrid systems that combine the two.

Shared memory machines support multiple processors sharing a single memory system. Each processor, taken individually, has equal and high-speed access to data in the memory. This style of programming is easy to comprehend since normal Fortran constructs are used to lay our data and access it. However, with multiple processors running at the same time, the memory system must be designed to be robust enough to handle the aggregate of all processors requests, or degradation will occur. Per processor cache memory can help mitigate the performance issues, but at some point serious degradation can occur, limiting the scalability of the program.

Distributed memory machines are built in a modular fashion. The basic component is a node. Each node contains a local memory system, and one or a small number of processors. Each processor in the node is a PE. These nodes are then interconnected with a special communications fabric or network. The communications fabric has a topology, or order to it that allows parallel communications between nodes. Topologies can vary from simple, such as rings, with two connections on each node for the left and right neighbors, to grids, with four connections (up, down, left, and right), to cubes and beyond. Hybrid systems are distributed memory machines where each node has several processing units, either multiple processors, multicore processors, or both. When evaluating various parallel processing architectures, communications costs can be extremely important. It is always beneficial to select techniques and machines with the lowest overhead possible in order to provide maximum scalability. However, when scaling from moderate to very high processor counts, it is difficult and costly to provide a shared memory solution.

## 12.2 Parallel Program Patterns

Three common patterns used in Fortran to structure source code for parallel computation are loop parallelism, fork/join, and multiple instruction, multiple data (MIMD) (see Reference [51]). The first concentrates on converting the iterations of time-consuming loops that execute one after another in serial fashion into iterations that execute in parallel. With the fork/join pattern, a unit of execution spawns a set of units of execution (UE) that execute in parallel, and then rejoin and continue as a single UE. When structured for MIMD, each parallel UE processes a set of instructions, each with its own set of data.

### Data Parallelism

Many computer vendors introduced array syntax extensions into their Fortran compilers for use with various parallel processing schemes, often referred to as data parallel computing (see Reference 71). Array syntax often allows the replacement of a small loop with a single assignment statement. Array syntax was successful enough that it was incorporated into Fortran 90, and has been extended since then. Array syntax is generally used in a shared memory environment, and is especially useful with SIMD computers, though SIMD instructions are not required. With extensions for data placement, it can also be used in a distributed memory environment.

In the mid-1990s, the High Performance Fortran (HPF) specification was developed. HPF extended the data parallel concept by adding directives for data placement, additional parallel constructs over Fortran 90, and a useful set of intrinsic procedures. However, some aspects of HPF were more difficult to implement than anticipated, so HPF was not widely adopted. Nonetheless, some HPF concepts were incorporated into Fortran 95. And others are useful to keep in mind while writing code in a data parallel style (see Reference [48]).

### Fork/Join

Many compilers have supported “directive-based” syntax to specify areas of code that could be parallelized, in particular, do loops. The problem for application developers was that different compilers used different directives to represent similar concepts. In response, in the mid-1990s, a consortium of
