+   • CL_MEM_READ_WRITE: This is the default. It means that an allocated memory buffer is readable and writable by kernels.

+   • CL_MEM_WRITE_ONLY : This buffer will be writable only for a kernel. The host code can both read and write to it.

+   • CL_MEM_READ_ONLY: The memory buffer will be read only from kernels. It is advised to use this type of memory buffer to store constant values that can be passed as constant memory to the kernels. It gives a hint about its purpose to the OpenCL platform.

+   • CL_MEM_USE_HOST_PTR: This type of memory buffer will use the given host memory as storage space. OpenCL implementation can, however, cache the data in this buffer, so this buffer in the host memory can be incoherent with the data visible by kernels. To assure the coherency of this memory, the programmer can use for example clEnqueueReadBuffer and clEnqueueWriteBuffer. This memory is very useful when dealing with algorithms run by the CPU. The buffers are used directly by the kernels, so there would be no memory transfers between the host memory and the device memory.

+   • CL_MEM_ALLOC_HOST_PTR: This value orders OpenCL to allocate a memory buffer in the host-accessible memory. This is also very useful for cooperation with the CPU. CL_MEM_ALLOC_HOST_PTR and CL_MEM_USE_HOST_PTR are mutually exclusive.

+   • CL_MEM_COPY_HOST_PTR: This value is also very commonly used. It means that OpenCL must copy the data pointed by the fourth value (ptr) into the newly created memory buffer. This value is commonly used in examples because it helps to write more compact codes.

+   • CL_MEM_COPY_HOST_WRITE_ONLY: This flag specifies that the host will only write to the memory object (using OpenCL APIs that enqueue a write or a map for a write). This can be used to optimize write access from the host (e.g., enable write-combined allocations for memory objects for devices that communicate with the host over a system bus such as PCIe).

+   • CL_MEM_COPY_HOST_READ_ONLY: This flag specifies that the host will only read the memory object (using OpenCL APIs that enqueue a read or a map for read). CL_MEM_HOST_WRITE_ONLY and CL_MEM_HOST_READ_ONLY are mutually exclusive.

+   • CL_MEM_COPY_HOST_NO_ACCESS: This flag specifies that the host will not read or write the memory object. Note that this flag is mutually exclusive with CL_MEM_HOST_WRITE_ONLY or CL_MEM_HOST_READ_ONLY.

Note that the distinction between constant and global memory applies only to the way a kernel sees them. From the host program, these are just memory buffers that can be accessed. On the other hand, the kernel does not have knowledge about physical location of memory buffers; it does not know if it is created, for example, with the CL_MEM_USE_HOST_PTR switch.

There is another way the host code allocates memory for a kernel – during setting parameters. Consider the kernel that takes a local memory pointer as a parameter. The host code sets that parameter for the kernel by passing the size of the buffer and NULL pointer. OpenCL implementation allocates the appropriate amount of local memory before the moment of kernel execution. This is described in detail in section 2.11.2.