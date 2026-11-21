# Table 6.5 Summary of the memory hierarchy characteristics.

| Type | Location | Access | Scope | Lifetime |
| :--- | :--- | :--- | :--- | :--- |
| Register | On-chip | R/W | Thread | Thread |
| Local | Off-chip | R/W | Thread | Thread |
| Shared | On-chip | R/W | Block | Block |
| Global | Off-chip | R/W | Grid | Controlled by host |
| Constant | Off-chip | R | Grid | Controlled by host |
| Texture | Off-chip | R | Grid | Controlled by host |

In the following sections we discuss how these different memory types can be effectively incorporated in our kernel designs, with the ultimate goal of extracting more GPU performance. The optimization of their use is reserved for later sections, allowing the reader to absorb the information at a more relaxed pace.

# 6.6.1 Local memory/registers

As discussed in Section 6.3, each multiprocessor gets a set of registers that are split amongst the resident threads. These are used to hold automatic variables declared in a kernel, speeding up operations that would otherwise require access to the global or shared memories.

A device's compute capability determines the maximum number of registers that can be used per thread. If this number is exceeded, local variables are allocated in the runtime stack which resides in off-chip memory and it is thus slow to work with. This off-chip memory is frequently called local memory, but it is actually the global memory that is used for this purpose. The "local" specifier just conveys the fact that whatever resides there is only accessible to a particular thread. Local memory locations can be cached by the L1 cache, so performance may not suffer much, but the outcome is application-specific.

The NVidia compiler will automatically decide on which variables will be allocated to registers and which will spill over to local memory. The nvcc compiler driver can be instructed to report the outcome of this allocation process with the -Xptxas -v or -ptxas option=-v switches:

```
$ nvcc -Xptxas -v warpfixMultiway.cu
ptxas info : 14 bytes gmem
ptxas info: Compiling entry function '_Z23foov' for 'sm_30'
ptxas info: Function properties for _Z23foov
8 bytes stack frame, 0 bytes spill stores, 0 bytes spill loads
ptxas info: Used 14 registers, 20 bytes cmem[0]
```

In the above example, the generated code uses 14 registers and 0 bytes are spilled over to local memory.

The number of registers used per thread influences the maximum number of threads that can be resident at an SM. For example, let us assume that a kernel is using 100 registers and it is invoked as blocks of 256 threads, which means each block requires 100 · 256 = 25,600 registers. If the target GPU for running the ker-