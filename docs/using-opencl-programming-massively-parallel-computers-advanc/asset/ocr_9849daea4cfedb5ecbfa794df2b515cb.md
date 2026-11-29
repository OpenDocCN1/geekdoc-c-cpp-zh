# Appendix A

# Comparing CUDA with OpenCL

# A.1. Introduction to CUDA

# A.1.1. Short CUDA Overview

CUDA is an OpenCL competitor and predecessor. It was developed by NVIDIA (http://nvidia.com, CEO: Jen-Hsun Huang). The first version of CUDA was unveiled in 2006, along with a new GeForce 8800 graphics card. The fourth stable version was released in May 2011. CUDA is a parallel computing architecture designed as a set of tools and programming APIs. It makes GPU programming possible with the limited set of language extensions. The CPU and GPU are treated as separate devices and can therefore be programmed independently. This allows incremental programming and gradual parallelization of any old sequential code. The typical CUDA installation contains NVIDIA GPU Computing SDK, a driver appropriate for the GPU used, and a standard set of compilers and development tools from third parties. CUDA is designed with portability in mind and can be applied to NVIDIA devices working on Windows, Linux, Mac or some mobile platforms. The learning curve, documentation and developer support are very good. However, in comparison to OpenCL, CUDA is limited to the devices from one company only.

# A.1.2. CUDA 4.0 Release and Compatibility

The current stable version of CUDA 4.0 works naturally only on machines equipped with NVIDIA GPU accelerators. The oldest and first CUDA-capable is the GeForce 8800, released in 2006. Nowadays, there are many CUDA-ready devices. The 4.0 release has several exciting features and improvements. Details can be found in the NVIDIA documentation attached to the 4.0 release. Some of the new possibilities include sharing GPUs across multiple threads, no-copy pinning of system memory and unified virtual addressing. There are improved developer tools, like the possibility of C++ debugging, a new version of the cuda-gdb debugger for Mac users, the NVIDIA Visual Profiler for C/C++ and a binary disassembler, to name a few. The most important files of internal content of the CUDA release are shown in the list below [27].