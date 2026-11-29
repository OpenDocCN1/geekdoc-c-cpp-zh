
## Execution time of GA for different implementations. Iterations count set to 60.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_257_0.png)

Figure 3.23: Comparison of execution time of genetic algorithm on different hardware.

## Experiment Configuration

The experiment was performed on two different machines. The configuration of the first machine was:

- AMD Radeon HD 5850
- Intel Core i5 760 x4 2.9GHz – family 6, model 30, stepping 5
- Linux Mint 10 32bit with updates for date 2011-09-16
- AMD APP SDK 2.4

The configuration of the second machine was:

- Intel(R) Core(TM) i7 CPU 920 @ 2.67GHz
- NVIDIA Tesla C2070
- Linux Ubuntu 11.04 with updates for date 2011-09-16
- OpenCL 1.1 CUDA 4.0.1

## Appendix A

### Comparing CUDA with OpenCL

### A.1. Introduction to CUDA

### A.1.1. Short CUDA Overview

CUDA is an OpenCL competitor and predecessor. It was developed by NVIDIA (http://nvidia.com, CEO: Jen-Hsun Huang). The first version of CUDA was unveiled in 2006, along with a new GeForce 8800 graphics card. The fourth stable version was released in May 2011. CUDA is a parallel computing architecture designed as a set of tools and programming APIs. It makes GPU programming possible with the limited set of language extensions. The CPU and GPU are treated as separate devices and can therefore be programmed independently. This allows incremental programming and gradual parallelization of any old sequential code. The typical CUDA installation contains NVIDIA GPU Computing SDK, a driver appropriate for the GPU used, and a standard set of compilers and development tools from third parties. CUDA is designed with portability in mind and can be applied to NVIDIA devices working on Windows, Linux, Mac or some mobile platforms. The learning curve, documentation and developer support are very good. However, in comparison to OpenCL, CUDA is limited to the devices from one company only.

### A.1.2. CUDA 4.0 Release and Compatibility

The current stable version of CUDA 4.0 works naturally only on machines equipped with NVIDIA GPU accelerators. The oldest and first CUDA-capable is the GeForce 8800, released in 2006. Nowadays, there are many CUDA-ready devices. The 4.0 release has several exciting features and improvements. Details can be found in the NVIDIA documentation attached to the 4.0 release. Some of the new possibilities include sharing GPUs across multiple threads, no-copy pinning of system memory and unified virtual addressing. There are improved developer tools, like the possibility of C++ debugging, a new version of the cuda-gdb debugger for Mac users, the NVIDIA Visual Profiler for C/C++ and a binary disassembler, to name a few. The most important files of internal content of the CUDA release are shown in the list below [27].

- nvcc: The command line compiler, which wraps compilation to different agents according to language type and destination platform. It will be called simply the “CUDA compiler” in the book. More detailed information about nvcc can be found in CUDA documentation, especially in nvccCompilerInfo.pdf, released by NVIDIA. nvcc accepts some standard compiler options and can be used in some cases as a drop-in-replacement for the whole build process, but it still requires regular system tools to work. For example, for MS Visual Studio compiler, it can translate its options into “cl” commands. The source code is split into host and GPU parts and compiled independently, using system compilers for host code and proprietary compilers/assemblers for GPU code. The whole process is done automatically, but developers can perform some of the stages on their own, using a number of nvcc options.

- include/* Essential files of the whole API and developers’ utilities:
  - cuda.h CUDA driver, the main API handler,
  - cudaGL.h, cudaVDPAU.h,
  - cuda_vdpau_interop.h are for Linux developers and contain a toolkit for OpenGL, as well as both driver and toolkit for VDPAU,
  - cuda3D9.h, cuda3D10.h, cuda3D11.h contain CUDA DirectX 9-11 headers for Windows,
  - cufft.h, cublas.h, cusparse.h, curand.h, curand_kernel.h, thrust/*, npp.h contain headers for APIs of computational libraries: CUFFT (Fast Fourier Transform), CUBLAS (Linear Algebra), CUSPARSE (Sparse Algebra), CURAND (Random Number Generators, API and device), Thrust (C++ library) and NPP (NVIDIA Performance Primitives),
  - nvcuvid.h, cuviddec.h, NV*, h_IN*.h video decoding headers for Windows and/or Linux (C-libraries for encoders and decoders for DirectDraw and DirectShow).

- Windows library files: cudart.lib, cublas.lib, cusparse.lib, curand.lib, npp.lib, nvcuvenc.lib, nvcuvid.lib,

- Linux library files: libcuda.so, libcublas.so, libcufft.so, libcusparse.so, libcurand.so, libpp.so

- Mac OS X library files: libcuda, libcudart, libcublas, libcufft, libcusparse, libcurand, libpp, all with the extension .dylib.

The support for the hardware and the software is quite good. Table A.1 shows the most important operating systems and compilers which can be used for CUDA programming. The columns with the numbers 32 and 64 mean the type of system architecture: 32 or 64 bit.

Unfortunately, right now (2011) there is no support for the gcc-4.5 compiler, although it is able to compile nearly all example SDK programs. In order to use gcc-4.5, one must manually edit host_config.h file, which usually resides at the /usr/local/cuda/include path. There is a section in this file which forces gcc to exit if its minor version is not below 5:

```
#if __GNUC__ > 4 || (__GNUC__ == 4 && __GNUC_MINOR__ > 4)
```

Table A.1: Operating systems and compilers supported by CUDA.

| Operating system | 32 | 64 | Kernel | Compiler | GLIBC |
|---|---|---|---|---|---|
| Windows 7/Vista/XP | | | | MSVCR (14.00), | |
| Windows Server: | x | x | | MSVCP (15.00), | |
| 2008 R2, 2008, 2003 | | | | MSVC2010 (16.00) | |
| SLES11 sp1 | x | x | 2.6.32.12-0.7-pae | gcc 4.3-62.198 | 2.11.1-0.17.4 |
| RHEL-6.0 | | x | 2.6.32-71.el6 | gcc 4.4.4 | 2.12 |
| Ubuntu-10.10 | x | x | 2.6.35-22-generic | gcc 4.4.5 | 2.12.1 |
| OpenSUSE-11.2 | x | x | 2.6.31-0.1 | gcc 4.4.1 | 2.10.1 |
| Fedora-13 | x | x | 2.6.33.5-124 | gcc 4.4.4 | 2.12 |
| RHEL-4.8 | | x | 2.6.9-89.ELsmp | gcc 3.4.6 | 2.3.4 |
| RHEL-5.5 | x | x | 2.6.18-194.el5 | gcc 4.4.2 | 2.5 |
| Mac OS X 10.6 | x | x | | gcc 4.1.2 | |
| Mac OS X 10.5.2+ | x | x | 10.0.0 | 4.2.1 (build 5646) | |
| Mac OS X 10.5+ | x | x | | | discontinued |
| Mac OS X 10.5.7 | x | x | 9.7.0 | 4.0.1 (build 5490) | discontinued |

Changing this line to:

```
#if __GNUC__ > 4 || ( __GNUC__ == 4 && __GNUC_MINOR__ > 5 )
```

allows gcc to compile even if its version is exactly 4.5. Notice the change from 4 to 5. This simple solution is rather a hack and should be avoided in production environments. However, it works in typical Linux installations, with newer gcc and glibc. It is obvious that NVIDIA will change this to a fully working version in the future.

The supported hardware list is quite long and can be found at the NVIDIA web page: http://www.nvidia.com/object/cuda_gpus.html.

### A.1.3. CUDA Versions and Device Capability

To distinguish between different CUDA versions working on different graphic processors, two numbers are introduced. The first is the compute capability, the second is the version number of CUDA Runtime and CUDA Driver APIs. Such numbers can be checked by running the deviceQuery program from the CUDA SDK package. An example of the information gained by this program for the NVIDIA GeForce GTX 590 is given below. These numbers are even more information can also be gained from a call to the cudaGetDeviceProperties function and by accessing elements from the structure it returns.

```
Device 1: "GeForce GTX 590"
CUDA Driver Version / Runtime Version 4.0 / 4.0
CUDA Capability Major/Minor version number: 2.0
Total amount of global memory: 151015936 bytes (150 Mebibytes)
(1) Multiprocessors x (2) CUDA Cores/MP: 512 CUDA Cores
GPU Clock rate: 1215 MHz (1.22 GHz)
Memory Clock rate: 1700 MHz
Memory Bus Width: 384-bit
L2 Cache Size: 786432 bytes
Max Texture Dimension Size (x,y,z) 1D=(65536), 2D=(65536,65535), 3D=(2048,2048,2048)
Max Layered Texture Size (dim) x layers 1D=(16384) x 2048, 2D=(16384,16384) x 2048
Total amount of constant memory: 65536 bytes
Total amount of shared memory per block: 49152 bytes
Total number of registers available per block: 32768
Warp size: 32
```
