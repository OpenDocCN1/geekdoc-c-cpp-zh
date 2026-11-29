# 2.1.11. Task Parallelism in OpenCL

In cases where an algorithm contains parallel tasks, different kernels execute on different compute units or processing elements. In this case, the number of work groups and the number of work items are one. Using task parallelism creates the potential for loss of efficiency due to load imbalance. This problem does not exist for data parallel processing, where all tasks are computationally identical but use different data sets. The task parallel processing can be accomplished by creating multiple kernels, but programmers must be aware of the workload balance problem.

# 2.2. How to Start Using OpenCL

There is need for clarification of terminology. The OpenCL standard provides definitions of multiple terms that are used in the book. The most important are [10]:

**Program**
An OpenCL program consists of a set of kernels. Programs may also contain auxiliary functions called by the **kernel** functions and constant data.

**Application**
The combination of the program running on the host and the OpenCL devices.

**Buffer Object**
A memory object that stores a linear collection of bytes. Buffer objects are accessible using a pointer in a kernel executing on a device. Buffer objects can be manipulated by the host, using OpenCL API calls.

OpenCL allows for computation in heterogeneous environments, so it is natural to define multiple levels of the standard – the platform, runtime and compiler. The OpenCL standard defines these three components as [10]:

**OpenCL Platform layer**
The platform layer allows the host program to discover OpenCL devices and their capabilities and to create contexts.

**OpenCL Runtime**
Runtime allows the host program to manipulate contexts once they have been created.

**OpenCL Compiler**
The OpenCL compiler creates program executables that contain OpenCL kernels. OpenCL C programming language, implemented by the compiler, supports a subset of the ISO C99 language with extensions for parallelism.

OpenCL libraries are usually included in hardware drivers. OpenCL application does not need any special compiler. The preferred language for writing OpenCL applications is C or C++, but it is also possible to use this technology with any language that supports linking to binary libraries. There are a number of wrapper libraries for many other languages. The most significant ones are:

+   - JOCL - the library enabling usage of OpenCL in Java applications [11].