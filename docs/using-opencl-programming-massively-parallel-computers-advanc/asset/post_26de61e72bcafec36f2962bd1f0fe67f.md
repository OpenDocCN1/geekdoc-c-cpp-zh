
### Table 1.3: Heterogeneous computer components.

| CPU |
|---|
| Name | Intel Core i7 920 |
| Number of cores | 4 |
| Number of threads per core | 2 |
| Speed | 2.67 GHz |
| Cache size | 8,192 KB |

| OpenCL view: |
|---|
| Global memory | 3,221 GB |
| Constant buffer size | 65,535 B |
| Local memory size | 32,768 B |

| Devices: |
|---|---|---|
| Device name | Tesla C2070 | Tesla C1060 |
| Device vendor | NVIDIA Corporation | NVIDIA Corporation |
| Device type | GPU | GPU |
| Device system | OpenCL 1.0 CUDA | OpenCL 1.0 CUDA |
| Max compute units | 14 | 30 |
| Max work item dimension | 3 | 3 |
| Max work item sizes | 1024/1024/64 | 512/512/64 |
| Max work group size | 1024 | 512 |
| Device max clock frequency | 1147 MHz | 1296 MHz |
| Device address bits | 32 | 32 |
| Max MemAlloc size | 1343 MB | 1823 MB |
| Global memory size | 5375 MB | 4095 MB |
| Local memory size | 48 kB | 16 kB |
| Max constant buffer size | 64 kB | 64 kB |

- 1. The sequential computation on the CPU is the longest.
- 2. In the second case, the 2-core CPU (4 logical cores) serves as the OpenCL device.
- 3. The fastest run was obtained by using the Tesla C2070 GPU as the OpenCL device.

### 1.7.5. Conclusions

- 1. The speedup measured by the ratio of sequential to parallel execution times increases with the problem size (the number of equations). Large sets of equations benefit more than smaller ones from the highly parallel heterogeneous computation.
- 2. Computing the entire CGM iteration on the device turns out to be a good strategy. Relatively slow inter-memories data transfers between iterations were avoided. Only initial data transfer was necessary.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_39_0.png)

Figure 1.18: Timing of three different cases of CGM computation.

- 3. An inferior alternative strategy was to compute on the device only the computationally most complex operation, the matrix/vector multiplication Ap in step 6.

Our observations in this section may apply to other similar numerical algorithms.

## Chapter 2

### OpenCL Fundamentals

### 2.1. OpenCL Overview

#### 2.1.1. What is OpenCL

OpenCL is a software system that lets programmers write a portable program capable of using all resources available in some _heterogeneous_ platform. A heterogeneous platform may include multi-core CPUs, one or more GPUs and other compute devices.

In principle, OpenCL can be used also for programming homogeneous systems such as Intel multi-core processors, where one core can be a host and the others provide improved performance by massive parallel processing.

#### 2.1.2. CPU + Accelerators

The majority of current parallel computing systems can be called hardware homogeneous. In homogeneous systems, similar computers or processors are interconnected into a single computer capable of parallel processing. The types of parallel systems include shared memory multiprocessors and clusters of whole computers. In this book, we consider the idea of parallel computation based on heterogeneity in which the system has two or more distinct types of processors: where the ordinary CPU, called the _host_, is responsible for managing functions of one or more highly parallel processors called the _devices_ (for example GPU devices controlled by a CPU host system). Devices are responsible for highly parallel processing that accelerates computation. These systems are called heterogeneous because they consist of very different types of processors.

The fundamental idea behind OpenCL is its independence from the vendor hardware and operating systems. This universality and portability has a price. The price is more programming effort and longer learning time.

#### 2.1.3. Massive Parallelism Idea

In the platform definition there is one _host_ plus one or more _compute devices_ (Fig. 2.1). Usually the host is a CPU. Every compute device is composed of one or several Compute Units (CU) that in turn are divided into Processing Elements (PE). This definition is represented in Fig. 2.1.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_41_0.png)

Figure 2.1: The OpenCL platform model as defined by the Khronos Group.

The idea of massive parallelism in OpenCL computing is rooted in the concept of the kernel C function. Two programs, a conventional C program and the equivalent OpenCL kernel program, are presented below for comparison. The kernel program is executed on a device.

A conventional C code:

```
void Add(int n, float *a, float *b, float *c)
{
    int i;
    for(i=0; i<n; i++)
        c[i] = a[i] + b[i];
}
```

An equivalent OpenCL kernel program:

```
__kernel
void Add(
    global const float* a,
    global const float* b,
    global float* c
)
{
    int id = get_global_id(0);
    c[id] = a[id] + b[id];
}
/* execute over n work items. */
```

The name work item, in more traditional terminology, means a thread. This kernel code is executed at each point in a data parallel problem domain. For example, for computing the sum of two matrices of size 1024 by 1024, there will be 1,048,576 kernel executions. In this case the problem domain of work-items is 2 dimensional. Please note that the concept of the C-loop has been replaced by the index space id. For the above vector addition problem, only one-dimensional work items index space is needed.

#### 2.1.4. Work Items and Workgroups

A two-dimensional domain of work items is shown in Fig. 2.2. Each small square is a workgroup that may have, for example, 128x128 work items. The significance of the workgroup is that it executes together. Also, work items within a group can communicate for coordination. On the other hand, work items in different workgroups can't communicate. For example, work items in work group (0,0) and (0,1) cannot communicate.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_42_0.png)

Figure 2.2: OpenCL 2-D work items domain.

#### 2.1.5. OpenCL Execution Model

An OpenCL program runs on a host CPU that submits parallel work to compute devices. In a data parallel case, all work items execute one kernel (a C function). In more general cases the OpenCL host program is a collection of kernels and other functions from the run time API library. The environment in which work items execute is called the context. It includes devices, memories and command queues. An OpenCL parallel execution model and context for managing compute devices is shown in Fig. 2.3.

#### 2.1.6. OpenCL Memory Structure

OpenCL memories are managed explicitly by the programmer, who has to move data from the host to device global memory, or vice versa.

**Global/Constant memories** are visible to all work-items. They are the largest and slowest memories used by devices. Constant memory is read only for the device but is read/write by the host.

**Local memory** is sharable within a workgroup. It is smaller but faster than global memory.

**Private memory** is available to individual work-items.

In addition, there is host memory on the CPU. It is important to remember that memory management is explicit and totally in the hands of the programmer, who is responsible for all data movements. Some of them, like CPU/device transfers, are very expensive. This problem can’t be overemphasized. The issue of minimizing data transfers is discussed further in sections 1.4 and B.1.4.

#### 2.1.7. OpenCL C Language for Programming Kernels

The OpenCL C language for programming kernels is a subset of ISO C99 but with some exclusions. These exclusions are: standard C99 headers, function pointers, recursion, variable length arrays and bit fields. On the other hand, there are several additions for work items and workgroups, vector types, synchronization and address space qualifiers.

OpenCL C includes also a number of built-in functions for work-item manipulation and specialized mathematical routines. Data types that can be used for programming kernels include scalars: char, short, int, long, float, bool, etc.; vector data types: different lengths and types of components; vector operations; and built-in functions.

#### 2.1.8. Queues, Events and Context

To submit a kernel for execution by a device, the host program has to create a command queue. This is done by calling an appropriate function in the OpenCL API run time library.

Once the command queue is created, the host can insert a kernel into the queue. When the device is available, it removes the kernel from the head of the queue for execution.

Fig. 2.3 shows the context, including two devices and corresponding queues. If the two kernels at the head of their respective queues are independent, they can execute in parallel on two compute devices. But if it is required that kernel A finish before kernel B can start executing, then this synchronization can be accomplished by using events. In this case, the event would be the completion of work by kernel A. The respective algorithm structure would decide if there is a need for the kernels’ execution synchronization.

When a computer contains several compute devices, it may be possible to implement task parallelism with double level parallelism. More than one kernel can execute in parallel, and each kernel executes on multiple work-items.
