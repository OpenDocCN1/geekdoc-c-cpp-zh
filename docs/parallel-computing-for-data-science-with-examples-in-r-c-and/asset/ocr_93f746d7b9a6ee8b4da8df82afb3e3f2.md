Each SM in turn consists of a number of _streaming processors_ (SPs)—the individual cores. The cores run threads, as with ordinary cores, but threads in an SM run in lockstep, to be explained below.

It is important to understand the motivation for this SM/SP hierarchy: Two threads located in different SMs cannot synchronize with each other in the barrier sense. Though this sounds like a negative at first, it is actually a great advantage, as the independence of threads in separate SMs means that the hardware can run faster. So, if the CUDA application programmer can write his/her algorithm so as to have certain independent chunks, and those chunks can be assigned to different SMs (we’ll see how, shortly), then that’s a “win.”

# ## 6.4.2.2 Threads

As we have seen, when you write a CUDA application program, you partition the threads into groups called blocks. The salient points are:

+   - The hardware will assign an entire block to a single SM, though several blocks can run in the same SM.

+   - Barrier synchronization is possible for threads within the same block.

+   - Threads in the same block can access a programmer-managed cache called, confusingly, _shared memory_.

+   - The hardware divides each block into _warps_, currently 32 threads to a warp.

+   - Thread scheduling is handled on a warp basis. When some cores become free, this will occur with a set of 32 of them. The hardware then finds a new warp of threads to run on these 32 cores.

+   - All the threads in a warp run the same instruction in lockstep. During the machine instruction fetch cycle, the same instruction will be fetched for all of the threads in the warp. Then in the execution cycle, each thread will either execute that particular instruction or execute nothing. The execute-nothing case occurs in the case of branches; see below.

This is the classical single instruction, multiple data (SIMD) pattern used in some early special-purpose computers such as the ILLIAC; here it is called _single instruction, multiple thread_ (SIMT).