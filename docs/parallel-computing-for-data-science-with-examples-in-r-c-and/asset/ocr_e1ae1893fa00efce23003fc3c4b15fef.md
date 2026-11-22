# ## 6.4.2.6 Latency Hiding in GPUs

In our code example in Section 6.4.1, we had one thread per row of the matrix. That degree of fine-grained parallelism may surprise those who are used to classical shared-memory programming. Section 2.7 did note that it may be beneficial to have more threads than cores, due to cache effects and so on, but in the multicore setting this would mean just a *few* more. By contrast, in the GPU world, it’s encouraged to have lots of threads,⁴ in order to circumvent the memory latency problems in GPUs: If the GPU operating system senses that there may be quite a delay in the memory access needed by a given thread, that thread is suspended and another is found to run; by having a large number of threads, we ensure that the OS will succeed in finding a new thread for this. Here we are using *latency hiding* (Section 2.5).

Note too that while the previous paragraph spoke of the OS sensing that *a* thread faces a memory delay, that was an oversimplification. Since threads are scheduled in warps, if just one thread faces a memory delay, then the entire warp must wait.

On the other hand, this is actually a plus, as follows. The global memory in GPUs uses *low-order interleaving*, which means that consecutive memory addresses are physically stored in simultaneously accessible places. And furthermore, the memory is capable of *burst mode*, meaning that one can request accesses to several consecutive locations at once.

This means we can reap great benefits if we can design our code so that consecutive threads access consecutive locations in memory. In that case, you can see why the NVIDIA designers were wise to schedule thread execution in warp groups, giving us excellent latency hiding.

# ## 6.4.2.7 Shared Memory

As noted earlier, the GPU has a small amount of *shared memory*, the term *shared* meaning that threads in a block share that storage. Access to shared memory is both low-latency and high-bandwidth, compared to access of global memory, which is off-chip. As noted, the size is small, so the programmer must anticipate what data, if any, is likely at any given time to be accessed repeatedly by the code. If data exists, the code can copy it from global memory to shared memory, and access the latter, for a performance win. In essence, shared memory is a programmer-managed cache.

⁴There are limits, however, and a request to set up too many threads may fail.