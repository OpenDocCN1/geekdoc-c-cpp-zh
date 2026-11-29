
![](img/29e9ab271849ab0a4bf7e849ca8bc15f_25_0.png)

Figure 1.10: The task parallel approach for OpenMP.

In the tiling technique applied to the matrix/matrix product operation, matrices are partitioned into tiles small enough so that the data for dot products can be placed in local (in the NVIDIA terminology, shared) memories. This way, slow access to global memory is avoided and smaller, but faster, local memories are used.

The tiling technique is one of the most effective ways for enhancing performance of heterogeneous computing. In the matrix/matrix multiplication problem, the NVIDIA GPU Tesla C1060 processor was used as a massively parallel acceleration device.

In general: the most important heterogeneous computing strategy for achieving efficient applications is optimizing memory use. This includes avoiding CPU-GPU data transfers and using fast local memory. Finally, a serious limitation of many current (2011) generation GPUs has to be mentioned. Some of them are not capable of running in parallel multiple kernels. They run only one kernel at a time in data parallel fashion. This eliminates the possibility of a task parallel program structure requiring multiple kernels. Using such GPUs, the only possibility of running multiple kernels would be to have multiple devices, each one executing a single kernel, but the host would be a single processor. The context for managing two OpenCL devices is shown in Fig. 2.3 in section 2.1.

## 1.3. History and Goals of OpenCL

### 1.3.1. Origins of Using GPU in General Purpose Computing

Initially, massively parallel processors called GPUs (Graphics Processor Units) were built for applications in graphics and gaming.

Soon the scientific and engineering communities realized that data parallel computation is so common in the majority of scientific/engineering numerical algorithms that GPUs can also be used for compute intensive parts of large numerical algorithms solving scientific and engineering problems. This idea contributed to creating a new computing discipline under the name General Purpose GPU or GPGPU. Several numerical algorithms containing data parallel computations are discussed in Section 1.6 of this Chapter.

As a parallel programming system, OpenCL is preceded by MPI, OpenMP and CUDA. Parallel regions in OpenMP are comparable to parallel kernel executions in OpenCL. A crucial difference is OpenMP's limited scalability due to heavy overhead in creating and managing threads. Threads used on heterogeneous systems are lightweight, hence suitable for massive parallelism. The most similar to OpenCL is NVIDIA's CUDA (Compute Unified Driver Architecture) because OpenCL heavily borrowed from CUDA its fundamental features. Readers who know CUDA will find it relatively easy to learn and use OpenCL after becoming familiar with the mapping between CUDA and OpenCL technical terms and minor programming differences.

The technical terminology differences are shown in Table 1.1.

Table 1.1: Comparison of terminology of CUDA and OpenCL

| CUDA | OpenCL |
| --- | --- |
| Thread | Work item |
| Block | Work group |
| Grid | Index space |

Similar one-to-one mapping exists for the CUDA and OpenCL API calls.

### 1.3.2. Short History of OpenCL

OpenCL (Open Computing Language) was initiated by Apple, Inc., which holds its trademark rights. Currently, OpenCL is managed by the Khronos Group, which includes representatives from several major computer vendors. Technical specification details were finalized in November 2008 and released for public use in December of that year. In 2010, IBM and Intel released their implementations of OpenCL. In the middle of November 2010, Wolfram Research released Mathematica 8 with an OpenCL link. Implementations of OpenCL have been released also by other companies, including NVIDIA and AMD. The date for a stable release of OpenCL 1.2 standard is November 2011.

One of the prime goals of OpenCL designers and specification authors has been portability of the OpenCL codes. Using OpenCL is not limited to any specific vendor hardware, operating systems or type of memory. This is the most unique feature of the emerging standard programming system called OpenCL. Current (2011) OpenCL specification management is in the hands of the international group Khronos, which includes IBM, SONY, Apple, NVIDIA, Texas Instruments, AMD and Intel.

Khronos manages specifications of OpenCL C language and OpenCL runtime APIs. One of the leaders in developing and spreading OpenCL is the Fixstars Corporation, whose main technology focus has been programming multi-core systems and optimizing their application performance. This company published the first commercially available book on OpenCL [5].

The book was written by five Japanese software specialists and has been translated into English. It is currently (2011) available from Amazon.com in paperback or the electronic book form. In the latter form, the book can be read using Kindle.

## 1.4. Heterogeneous Computer Memories and Data Transfer

### 1.4.1. Heterogeneous Computer Memories

A device's main memory is the *global memory* (Fig. 1.11). All work items have access to this memory. It is the largest but also the slowest memory on a heterogeneous device. The global memory can be dynamically allocated by the host program and can be read and written by the host and the device.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_27_0.png)

Figure 1.11: Heterogeneous computer memories. Host memory is accessible only to processes working on the host. Global memory is a GPU memory accessible both in read and write for a kernel run on the GPU device. Constant memory is accessible only for read operations.

The *constant memory* can also be dynamically allocated by the host. It can be used for read and write operations by the host, but it is read only by the device. All work items can read from it. This memory can be fast if the system has a supporting cache.

*Local memories* are shared by work items within a work group. For example, two work items can synchronize their operation using this memory if they belong to the same work group. Local memories can't be accessed by the host.

Private memories can be accessed only by each individual work item. They are registers. A kernel can use only these four device memories.

In contrast, the host system can use the host memory and the global/constant memories on the device. If a device is a multicore CPU, then all device memories are portions of the RAM.

### 1.4.2. Data Transfer

It has to be pointed out that all data movements required by a particular algorithm have to be programmed explicitly by the programmer, using special commands for data transfer between different kinds of memories. To illustrate different circumstances of transferring data, consider two algorithms: algorithm 1 for matrix-matrix multiplication and algorithm 2 for solving sets of linear equations Ax = b with a positive definite matrix A. Algorithm 2 is an iterative procedure called The Conjugate Gradient Method (CGM).

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_28_0.png)

Figure 1.12: Data transfer in matrix/matrix multiplication.

Executing a matrix/matrix multiplication algorithm requires only two data transfer operations. They are shown in Fig. 1.12 by thick arrows. The first transfer is needed to load matrices A and B into the device global memory. The second transfer moves the resulting matrix C to the host RAM to enable printing the results by the host.

The second algorithm is the Conjugate Gradient Method (CGM) discussed in section 1.6. It is assumed that every entire iteration is computed on the GPU device. Fig. 1.13 shows the algorithm flow.

CGM is executed on a heterogeneous computer with a CPU host and a GPU device. The thick arrow indicates data transfer from the CPU memory to the device global memory. Except for the initial transfer of the matrix A and the vector p and one bit after every iteration, there is no need for other data transfers for the CGM algorithm.

### 1.4.3. The Fourth Generation CUDA

The most recent (March 2011) version of NVIDIA's Compute Unified Device Architecture (CUDA) brings a new and important memory technology called Unified Virtual Addressing (UVA). UVA provides a single address space for merged CPU memory
