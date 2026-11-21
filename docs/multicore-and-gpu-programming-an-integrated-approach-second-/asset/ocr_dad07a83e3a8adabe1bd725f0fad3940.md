# Table 7.2 OpenCL memory regions access and lifetime.

| Region | Host access | Kernel access | Definition | Lifetime |
|---|---|---|---|---|
| Global memory | R/W | R/W | global or __global | Program |
| Constant memory | R/W | R | constant or __constant | Program |
| Local memory | - | R/W | local or __local | Work group execution |
| Private memory | - | R/W exclusive to work item | Local variables and non-pointer kernel arguments | Work item execution |

similarly, this part of the program design (i.e., data placement) to be of critical importance.

The placement and scope of device data can be controlled by using appropriate keywords or by how data is defined within a kernel. A summary of the memory regions characteristics is presented in Table 7.2.

OpenCL manages device data in the form of three types of objects, which can reside in global or constant memory:

+   - Buffers: a buffer is the equivalent of a 1D array in C.
+   - Images: designated for storing image data. The exact storage arrangement depends on the device specifics. Image objects are supposed to provide accelerated access to image data by utilizing the specialized hardware provided by a device.
+   - Pipes: placeholders for arbitrary data channels called packets. Pipes behave as FIFO queues and they are designed for supporting producer–consumer software designs.

The memory region qualifiers listed in Table 7.2 are used in combination to the aforementioned objects to control device memory data placement. In the following section we discuss the setup and management of buffer objects. Images and pipes are discussed in Sections 7.5.3 and 7.5.4, respectively.

# ## 7.5.1 Buffer objects

OpenCL devices can have distinct memory spaces from the CPUs that host them. In order for input data to become available to them and for computation results to be collected by the host, data need to be transferred between the host and the device.

Transfers can be implicit or explicit. Transfers do not take place if a device shares the host's RAM, as for example is the case for integrated GPUs. However, for the sake of consistency, data movements need to be programmed in a program's logic regardless. The OpenCL runtime can take care of the specifics of the data movements, while the programmer needs to address their timing by sequencing them properly in regard to kernel executions.