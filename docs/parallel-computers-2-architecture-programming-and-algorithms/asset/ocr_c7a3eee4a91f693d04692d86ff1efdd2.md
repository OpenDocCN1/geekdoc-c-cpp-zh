Perfect scheduling occurs when it is possible to give (1/p)th of the work to each processor, when \(T_p = T_1/p\) and \(E_p = 1\). If the work cannot be exactly balanced between the \(p\) processors, then some processors finish before others and become idle, making \(T_p > T_1/p\) and \(E_p < 1\). For this reason scheduling is sometimes referred to as load balancing.

If \(r_\infty\) is the maximum performance of the p-processor system, then each processor has a maximum performance of \(r_\infty/p\). Also, if we consider the processors to be serial computers (\(n_{1/2} = 0\)), as would be the case if they were microprocessors, and let the work be quantified as s floating-point arithmetic operations, then the time to perform all the work on one processor is

\(T_1 = \frac{s}{r_\infty(p)} = \frac{sp}{r_\infty}\) (1.14)

and the time for parallel execution on \(p\) processors is

\(T_p = \frac{T_1}{p E_p} = \frac{s}{r_\infty E_p}\). (1.15)

# (ii) Synchronisation or grain size parameter: \(S_{1/2}\)

We introduce the synchronisation overhead into the above timing formula (1.15) by defining the concept of work segment as the basic unit out of which MIMD programs are built up. A work segment is a body of work lying between two synchronisation points, which is scheduled into p completely independent tasks, one of which is given to each of the p processors. 'Independent' means that there is no communication (i.e. data transfer) between the tasks of the work segment. The extent of the work segment is determined by the fact that it lies between two synchronisation points. That is to say all work started prior to the work segment must finish before the work segment is started, and all work within the segment must finish before the next part of the program proceeds. In scientific programming the amount of work is usually equated to the number of floating-point operations in the segment.

If the amount of work that is divided up for independent parallel execution on the p processors is large, we say that the grain of the parallelism is large, or that the program exhibits large-grain parallelism. Similarly, if the amount of work divided up is small, we speak of small-grain parallelism. The main difference between simd and mimd programming is the grain size of the program parallelism. In simd computing synchronisation takes place by hardware after every vector operation and the grain of the parallelism is equal to the vector length and is often quite small. In mimd computing the grain size is usually much greater and may involve a whole phase of an