![](bbox=[0.25, 0.06, 0.78, 0.36])

Figure 0.7: Simplified diagram of some typical stages in a processor instruction pipeline: Instruction fetch, decode, execute, memory access, and write back.

this algorithmic information. Accessing an element of x will cause subsequent elements to be loaded into the cache line, ready for the next iteration. The structure declaration, suggested by Intel, for c_screen_3D makes use of a Pentium 4 specific characteristic; reading/writing 16 bytes from/to 16-byte aligned storage is the most efficient way to use the storage pipeline. Intel points to a possible 10% to 20% performance improvement through modifications that optimize cache usage; a sufficiently large improvement to warrant using the nonobvious, possibly more complex, data structures in some competitive markets.

storage dividing up

# ## Dividing up storage

Many host operating systems provide the ability for programs to make use of more storage than the host has physical memory, so-called *virtual memory*. This virtual memory is divided up into units called *pages*, which can be swapped in/out of memory to/from disk with pages that have not been recently accessed making way for pages that are needed immediately.[570] There is a severe performance penalty on accesses to data that has been swapped out to disk (i.e., some other page needs to be swapped out and the page holding the required data items swapped back into memory from disk). Developers can organize data accesses to try to minimize this penalty. A translator might attempt to do this automatically, for instance, by adding code to a program that tells the OS to load those pages calculated to be needed in the near future back into main storage before they are actually accessed,[1090] or by giving the OS information on those storage locations that are unlikely to be needed in the near future.[166]

# ## Speeding up instruction execution

processor pipeline

A variety of techniques are used to increase the number of instructions executed per second. Most processors are capable of executing more than one instruction at the same time. The most common technique, and one that can affect program behavior, is *instruction pipelining*. Pipelining breaks instruction execution down into a series of stages (see Figure 0.7). Having a different instruction processed by each stage at the same time does not change the execution time of a single instruction. But it does increase the overall rate of instruction execution because an instruction can complete at the end of every processor cycle. Many processors break down the stages shown in Figure 0.7 even further. For instance, the Intel Pentium 4 has a 20-stage pipeline.

The presence of a pipeline can affect program execution, depending on processor behavior when an exception is raised during instruction execution. A discussion on this issue is given elsewhere.

signal in- interrupt abstract ma (chip processing)

Other techniques for increasing the number of instructions executed per second include: VLIW (Very Long Instruction Word) in which multiple operations are encoded in one long instruction, and parallel execution in