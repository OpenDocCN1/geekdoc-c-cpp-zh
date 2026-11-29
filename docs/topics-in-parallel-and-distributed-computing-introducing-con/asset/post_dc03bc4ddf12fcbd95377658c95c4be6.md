
![](img/3a2b81c338fc85031426a5c50f88eb20_89_0.png)

turns out that both of these factors are mitigated on that system. To test the overhead, we ran a program that repeatedly created and joined threads with minimal workloads. Overhead caused the parallel version of this program to run more slowly than the serial version on both systems, but the slowdown was less on the Linux system, indicating lower overhead. (The exact cause is unclear, but the Linux system has newer hardware running a more recent operating system and a newer version of the compiler.) The expected effect of jitter is also reduced on the Linux system since it has many cores beyond the two needed for our threads, allowing it to run other things without interrupting our threads.

As a side note, the differences we observed between systems should impress upon readers the need to test the module code on their system before using it in class. With OpenMP, this is particularly important because of the compiler’s increased role. For example, a more aggressive compiler might reorder the nested loops to improve cache performance and thus eliminate the programmer’s ability to try both orders.

## Dynamic scheduling

The final step in our illustration of parallelizing the Mandelbrot program is actually an alternative to our manual adjustments to improve load balancing. The idea is to change how the loop iterations are distributed between the threads. Up to this point, all the variations implicitly use what is called static scheduling, meaning that the iterations assigned to each thread are determined before the loop begins. The alternative is dynamic scheduling, in which the iterations are broken into small groups that are then assigned to threads as the loop runs. This requires more coordination between the threads, and the resulting overhead is why static scheduling is the default behavior. For our problem, however, dynamic scheduling improves the load balance by allowing a thread that runs faster iterations to do more of them than a thread that runs slower iterations.

To enable dynamic scheduling, we add schedule(dynamic) to the pragma as follows:

```
#pragma omp parallel for private(x,y,color) schedule(dynamic)
for (int i = 0; i < numCols; i++) {
    for (int j = 0; j < numRows; j++) {
        //set pixel[i][j]
    }
}
```

With this change, the program achieves a speedup of 1.94, equal to the best speedup previously achieved. The overhead of dynamic scheduling can hurt performance if the iterations are well balanced, but this example shows that it can be very effective when iterations require significantly different amounts of work; dynamic scheduling achieved the same performance without the previous efforts to hand-tune the load balance.

## 4.3.4 PARALLELIZATION USING EXPLICIT THREADS

An alternative way to use the Mandelbrot module is to parallelize this program using pthreads, std::thread, or Java threads instead of OpenMP. Hand-written thread code can be used to demonstrate any of the concepts discussed in this section except for dynamic scheduling, which is more complicated to implement by hand. Both the OpenMP approach and the explicit threading approach have advantages. The advantage of OpenMP is that the ease of adding pragmas allows the four main versions of the parallel program (parallelizing i loop or j loop, swapping the loops or not swapping them) to be tested in a relatively short time. Implementing these four versions using explicit threading code would take significantly longer and have a much greater risk that bugs are introduced. Thus, the OpenMP approach is preferable for demonstrating the high-level concepts of load balance and parallel overhead. The disadvantage of using OpenMP instead of explicit threading code is the danger that students see it as “magic” that parallelizes their program without requiring an understanding of the underlying mechanism.

Because of the different advantages of each approach, the author advocates using both when teaching the Mandelbrot module. By the end of the module, the students have both written explicit threading code for a couple of the versions and used OpenMP to explore the entire space of possibilities. The author’s inclination is to take a top-down approach by presenting the idea of threads, having students do the OpenMP version of the module for the high-level concepts, and then having them write explicit threading code. Other instructors could also use this material for a bottom-up approach in which students first write explicit threading code and then move on to OpenMP.

## REFERENCES

- [1] D. Bunde, A short unit to introduce multi-threaded programming. in: Proceedings of the Consortium for Computing Science in Colleges—Midwest Region Conference, 2009, pp. 9-20.
- [2] Resources for multi-threaded intro assignment, URL http://faculty.knox.edu/dbundteaching/threadIntro/.
- [3] Mandelbrot set, URL http://en.wikipedia.org/wiki/Mandelbrot_set.
- [4] Resources for parallel mandelbrot assignment, URL http://faculty.knox.edu/dbundteaching/mandelbrot/.

## Introducing parallel and distributed computing concepts in digital logic

Ramachandran Vaidyanathan, Jerry L. Trahan and Suresh Rai
Louisiana State University

**Relevant core courses impacted:** This chapter is primarily directed at a first digital logic course but will indirectly impact learning in several courses such as courses in computer architecture and algorithms (including parallel and distributed), networking and interconnects, and computational complexity.

**Relevant parallel and distributed computing topics:** For a course whose primary focus is outside parallel and distributed computing (PDC), many of the PDC topics covered would be at the lower end of the Bloom taxonomy. However, we expect the real benefit of the proposed early exposure to PDC concepts would be in subsequent courses that address PDC topics more directly. The early (indirect) exposure to PDC would build a framework onto which subsequently covered PDC topics can latch, leading to improved learning and retention. Table 5.1 shows the expected pedagogical level for a set of PDC concepts corresponding to the digital logic topics discussed in this chapter.

**Learning outcomes:** The main purpose of this chapter is to provide a framework for introducing PDC topics while teaching digital logic. The following set of possible learning outcomes must be viewed in this context:

- Recognize basic interconnection structures—for example, tree, bus, mesh, and torus.
- Identify and apply parallel and sequential structures in hardware—for example, identify the critical path in a circuit, explain concurrency in a carry-look-ahead adder, identify time-size trade-offs in circuits such as adders; adjust parallelism in circuits to adjust delay.
- Understand the concepts of recursive decomposition and divide and conquer—for example, apply recursive decomposition to circuit design (such as in a multiplexer); recognize the parallelism in independent branches of a recursion.

## Table 5.1 Pedagogical Levels for PDC Concepts, Using K (know the term), C (comprehend so as to paraphrase or illustrate it), and A (apply in some way)

| PDC Concept | 5.1 | 5.2 | 5.3 | 5.4 | 5.5 | 5.6 |
|---|---|---|---|---|---|---|
| Concurrency, sequential/parallel Interconnects, topologies | | C | C | C | C | A |
| Performance measures (latency, scalability, efficiency, trade-offs) | K | C | C | | | A |
| Recursive decomposition divide and conquer | | | K | C | C | C |
| Prefix computation (As)synchrony Pipelining | K | C | | A | | |
| Data hazards | | | K | | | |
| Buses, shared resources | | K | K | | | K |
| Complexity, asymptotics | K | | | | | |
| Dependencies, task graphs | | | K | | | |
| Broadcast, multicast | | K | | | | |
| Reduction, convergecast | | K | | | C | |

- Understand the concept of a prefix computation—for example, explain the prefix computations present in a carry-look-ahead adder and in a synchronous counter.
- Explain the difference between synchronous and asynchronous operations—for example, asynchronous nature of latches and ripple counters.
- Understand the concept of an ideal pipeline—for example, as a generalization of a shift register; as a form of parallelism.

**Context for use:** Hardware is inherently parallel, and digital logic provides a fertile ground for exploring fundamental ideas in PDC at an early stage of the curriculum. It affords instructors an early opportunity to introduce key PDC concepts to which many students in electrical and computer engineering would otherwise not be exposed until much later in the academic program. Even for those students who receive exposure to PDC concepts early in their programs, the digital logic context provides a different setting that serves to broaden their perspectives and understanding of key concepts in both PDC and digital logic.

This chapter is intended to help the instructor incorporate PDC in the coverage of standard digital logic topics, rather than allocate separate instruction time specifically for PDC. It does not seek to add new topics to the digital logic course. Rather, it suggests a framework in which PDC topics can be introduced
