![](bbox=[0.23, 0.12, 0.82, 0.35])

FIGURE 1.9 Block diagram of AMD's Epyc Rome 7742 CPU.

cache locality can be a significant decision factor for thread placement. For this reason the chip can be configured in software as a NUMA platform in four different ways, from treating the whole CPU as a single NUMA domain (i.e., as if all nodes have equal cost access to all available memory), to breaking it into one NUMA domain per CCX [42], for a total of 16 groups of four cores.

# 1.3.5 Fujitsu A64FX: compute memory integration

Fujitsu's A64FX is an ARM-based processor that powers the most powerful machine in the world at the time of this writing: Japan's Fugaku. A64FX delivers performance by (a) implementing the ARMv8.2-A instruction set with 512-bit Scalable Vector Extensions (SIMD instructions similar to Intel's AVX) and more importantly (b) tightly integrating the CPU with 32 GiB of HBM2 memory, able to deliver a bandwidth of 1 TiB/sec to the cores (256 GiB per HBM2 module). This approach is similar to how memory is attached to NVidia's A100 accelerator (see Fig. 1.10), and it is not the only similarity between this CPU and contemporary GPUs.

A block diagram of A64FX can be seen in Fig. 1.11. A64FX is made up of four core complex groups (CMGs), offering a total of 52 cores [52]. Each CMG contains 12 compute cores and one helper core that is responsible for executing OS duties, performing I/O, etc. As each CMG is attached directly to an HBM2 module, an L3 cache is unnecessary, saving both silicon real estate and the energy required to run it. The four CMG modules are connected internally by a network in a similar fashion to the Cell BE and Xeon Phi before it.

Having the memory and the CPU share the same substrate means that the memory capacity and speed is no longer a design capability or concern, but it offers a huge advantage in speed, energy efficiency, cooling, and packaging, all key factors in HPC installations.