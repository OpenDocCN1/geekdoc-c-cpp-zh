Once you start enhancing auto-vectorization, the compiler adds CPU-specific code into your application — that is, code that will not run on every CPU.

CPU dispatch (sometimes called multipath auto-vectorization) is a means whereby you can add several coexisting specialized paths to your code. Figure 4-11 illustrates the concept. The compiler generates the specialized paths when you use the /Qax option, rather than the /Qx option. (Notice the extra a.)

![](bbox=[0.146, 0.243, 0.75, 0.508])

When the code is run, the CPU is first identified using the CPUID instruction. The most appropriate code path is then selected based on the instruction set your CPU can support. When you use the /Qax option, the compiler generates a default path and one or more specialized paths.

You can set the specification of the default path with either the /arch option or the /Qx option. If you think your code will ever be run on a non-Intel CPU, you must not use the /Qx option to create the default path, but rather use the /arch option. For non-Intel devices, the default path is always taken.

Table 4-10 gives some examples of how to use the /Qax option.

| | EXAMPLE | DEFAULT Intel | DEFAULT Non-Intel | SPECIALIZED Intel | SPECIALIZED Non-Intel |
|---|---|---|---|---|---|
| 1 | /QaxSSE2 | SSE2 | SSE2 | SSE2 | N/A |
| 2 | /QaxSSE3 | SSE2 | SSE2 | SSE3 | N/A |
| 3 | /QaxAVX /arch:SSE3 | SSE3 | SSE3 | AVX | N/A |
| 4 | /QaxAVX,SSE4.1 | SSE2 | SSE2 | AVX and SSE4.1 | N/A |
| 5 | /QaxAVX /QxSSE3 | SSE3 | Error | AVX | Error |