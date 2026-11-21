![](bbox=[0.35, 0.12, 0.65, 0.275])

FIGURE 1.6 Photo of NVIDIA's A100 GPU.

# 1.3.3 Multicore to many-core: TILERA's TILE-Gx8072 and Intel's Xeon Phi

GPUs have been hosting hundreds or thousands of – admittedly simple – computing cores for more than a decade. But they can do so while being effective under special circumstances typical of graphics workloads. Achieving the same feat for a general-purpose CPU, capable of running operating system tasks and application software, is a different ball game. The two designs that have managed to accomplish this feat are putting in silicon, well-known network configurations that have been used to build parallel machines in the past decades. It is a miniaturization success story.

The first manifestation of the many-core paradigm came in the form of TILERA's TILE64 co-processor, released in August 2007. TILE64 offered 64 cores arranged in a 2D grid. Later designs offered by TILERA came in different configurations, including 9, 16, 36, and 72 cores. The block diagram of the 72-core variant, i.e., TILE-Gx8072, is shown in Fig. 1.7. The 2D grid of communication channels called the iMesh Interconnect comes with five independent mesh networks that offer an aggregate bandwidth exceeding 110 Tbps. The communication is done via non-blocking, cut-through switching with one clock cycle per hop. Each core has 32 KiB data and 32 KiB instruction L1 caches and a 256 KiB L2 cache. An 18 MiB L3 coherent cache is shared between the cores. Access to the main RAM is done via four DDR3 controllers.

The TILE-Gx8072 CPU is targeting networking (e.g., filtering, throttling), multimedia (e.g., transcoding), and cloud applications. Networking receives a lot of attention as attested by the 32 1-Gbps ports, the eight 10-Gbps XAUI ports, and the two dedicated compression and encryption acceleration engines (MICA).

As with a GPU, TILERA's chip can be used as a co-processor to offload heavy computational tasks from the main CPU/host. Four multi-lane PCIe interfaces are available to accelerate the transfer of data from/to the host. It can also be used as