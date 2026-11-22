This kind of parallelism is not scalable—that is, the program’s performance will not keep increasing once you have matched the number of cores with the number of parallel strands. It is still worth considering, especially if you have two or more blocks of code that consume a significant amount of time. In this section, a short series of function calls are parallelized in two different ways, as shown in Figure 7-4.

Figure 7-4 (a) shows the layout of the serial program, alongside two parallel patterns. In Figure 7-4 (b) all three functions are run in parallel. Figure 7-4 (c) assumes Work1() and Work2() have a dependency, and so their order of execution must be maintained by running them in the same parallel strand.

The potential speedup for each solution is limited by the number of parallel strands in the program. Figure 7-4 (c), for example, has only two parallel strands, with its maximum potential speedup being achieved on a 2-core CPU. If you ran the code on a 3-core CPU, it wouldn’t run any faster. Similarly, Figure 7-4 (b)’s maximum speedup will be achieved on a 3-core CPU.

At the end of the parallelized sections, there is a barrier that can be crossed only after all the threads have completed executing the individual strands.

![](bbox=[0.09, 0.45, 0.9, 0.65])

FIGURE 7-4: Functional parallelism

# The Serial Version

Listing 7-4 holds the serial version of the code and has three functions: Work1(), Work2(), and Work3(). Each function prints a message at its entry and exit. The Delay() function slows down the execution time by iterating through a large loop.

If you decide to build any of the examples in this section, build them unoptimized using the /Od (Windows) or -O0 (Linux) compiler flag; otherwise, the compiler will “optimize-away” most of the code.