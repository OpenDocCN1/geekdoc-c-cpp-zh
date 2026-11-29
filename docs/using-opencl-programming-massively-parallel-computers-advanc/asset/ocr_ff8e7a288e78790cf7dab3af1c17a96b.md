merical algorithms containing data parallel computations are discussed in Section 1.6 of this Chapter.

As a parallel programming system, OpenCL is preceded by MPI, OpenMP and CUDA. Parallel regions in OpenMP are comparable to parallel kernel executions in OpenCL. A crucial difference is OpenMP's limited scalability due to heavy overhead in creating and managing threads. Threads used on heterogeneous systems are lightweight, hence suitable for massive parallelism. The most similar to OpenCL is NVIDIA's CUDA (Compute Unified Driver Architecture) because OpenCL heavily borrowed from CUDA its fundamental features. Readers who know CUDA will find it relatively easy to learn and use OpenCL after becoming familiar with the mapping between CUDA and OpenCL technical terms and minor programming differences.

The technical terminology differences are shown in Table 1.1.

Table 1.1: Comparison of terminology of CUDA and OpenCL

| CUDA | OpenCL |
| --- | --- |
| Thread | Work item |
| Block | Work group |
| Grid | Index space |

Similar one-to-one mapping exists for the CUDA and OpenCL API calls.

# 1.3.2. Short History of OpenCL

OpenCL (Open Computing Language) was initiated by Apple, Inc., which holds its trademark rights. Currently, OpenCL is managed by the Khronos Group, which includes representatives from several major computer vendors. Technical specification details were finalized in November 2008 and released for public use in December of that year. In 2010, IBM and Intel released their implementations of OpenCL. In the middle of November 2010, Wolfram Research released Mathematica 8 with an OpenCL link. Implementations of OpenCL have been released also by other companies, including NVIDIA and AMD. The date for a stable release of OpenCL 1.2 standard is November 2011.

One of the prime goals of OpenCL designers and specification authors has been portability of the OpenCL codes. Using OpenCL is not limited to any specific vendor hardware, operating systems or type of memory. This is the most unique feature of the emerging standard programming system called OpenCL. Current (2011) OpenCL specification management is in the hands of the international group Khronos, which includes IBM, SONY, Apple, NVIDIA, Texas Instruments, AMD and Intel.

Khronos manages specifications of OpenCL C language and OpenCL runtime APIs. One of the leaders in developing and spreading OpenCL is the Fixstars Corporation, whose main technology focus has been programming multi-core systems and optimizing their application performance. This company published the first commercially available book on OpenCL [5].

The book was written by five Japanese software specialists and has been translated into English. It is currently (2011) available from Amazon.com in paperback or the electronic book form. In the latter form, the book can be read using Kindle.