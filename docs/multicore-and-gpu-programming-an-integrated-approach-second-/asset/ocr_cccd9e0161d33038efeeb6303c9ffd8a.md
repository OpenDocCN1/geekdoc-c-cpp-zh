# Table 6.2 A sample list of GPUs and their SM capabilities in terms of INT32 cores. In Ampere INT32 and FP32 cores can execute in parallel, which justifies Nvidia in reporting 10496 cores in the RTX 3090 official documentation. In reality we have 5248 INT32 and 5248 FP32 cores.

| Archit. | GPU | Cores | Cores/SM | SM | CC |
|---|---|---|---|---|---|
| Ampere | RTX 3090 | 5248 | 64 | 82 | 8.6 |
| Ampere | A100 | 6912 | 64 | 108 | 8.0 |
| Turing | RTX 2080 Ti | 4352 | 64 | 68 | 7.5 |
| Turing | RTX 2070 Super | 2560 | 64 | 40 | 7.5 |
| Pascal | GTX 1080 Ti | 3584 | 128 | 28 | 6.1 |
| Pascal | GTX 1070 | 1920 | 128 | 15 | 6.1 |
| Maxwell | GTX 980 | 2048 | 128 | 16 | 5.2 |
| Kepler | GTX Titan | 2688 | 192 | 14 | 3.5 |
| Kepler | GTX 780 | 2304 | 192 | 12 | 3.5 |

can be used to query this number). The benefit of interleaving the execution of warps is to hide the latency associated with memory access, which can be significantly high.

Threads in a block are split into warps according to their intrablock thread-ID as calculated by the formula in Listing 6.2, if we set to zero the grid-related terms:

```
int myID = threadIdx.z * blockDim.x * blockDim.y +
threadIdx.y * blockDim.x +
threadIdx.x;
```

An SM can switch seamlessly between warps as each thread gets its own set of registers. Each thread actually gets its own private execution context that is maintained on-chip. This contradicts the arrangement used by multi-threading on CPUs, where a very expensive context switch (involving the saving of CPU registers) across companies thread switching.

Each SM can have multiple warp schedulers, e.g., in Ampere there are four. This means that up to four independent instruction sequences from four warps can be issued simultaneously. Additionally, each warp scheduler can issue up to two instructions as long as they are independent, i.e., the outcome of one does not depend on the outcome of the other. This is known as instruction-level parallelism (ILP). As an example, let us consider the following code:

```
a = a * b;
d = b + e;
```

These two statements can be executed concurrently, while the following example does not present such an opportunity due to the dependency between the two statements:

```
a = a * b;
d = a + e; // needs the value of a
```