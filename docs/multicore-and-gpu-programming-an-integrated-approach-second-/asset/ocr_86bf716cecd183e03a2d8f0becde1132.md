![](bbox=[0.26, 0.12, 0.73, 0.41])

# FIGURE 1.7 Simplified block diagram of TILERA's TILE-Gx8072 chip.

a stand-alone platform because it runs a Linux kernel. TILERA offers its Multi-core Development Environment (MDE) as a software development platform for its chips. MDE is built upon OSS tools, such as the GNU C/C++ compiler, the Eclipse IDE, Boost, Thread Building Blocks (TBB), and other libraries. Hence, it leverages existing tools for multicore development, keeping compatibility with a wealth of languages, compilers, and libraries. Chapters 3 and 8 cover tools and techniques that are suitable for developing software for TILERA’s chips.

Intel’s entry in the many-core arena came a much later date (2012), but it was not less spectacular. It is a telling fact that at the time of its introduction, the Intel Xeon Phi was a building block of 2 of the 10 supercomputers topping the Top500 list.³

Xeon Phi comes equipped with 61 x86 cores that are heavily customized Pentium cores. The customizations include the ability to handle four threads at the same time in order to hide pipeline stalls or memory access delays and a special 512-bit wide Vector Processing Unit (VPU) that operates in SIMD mode to process 16 single-precision or 8 double-precision floating point numbers per clock cycle. The VPU also has an Extended Math Unit (EMU) to handle transcendental functions such as reciprocal, square root, and exponential functions on vectors. Each core comes equipped with 32 KiB data and 32 KiB instruction L1 caches and 512 KiB L2 coherent cache.