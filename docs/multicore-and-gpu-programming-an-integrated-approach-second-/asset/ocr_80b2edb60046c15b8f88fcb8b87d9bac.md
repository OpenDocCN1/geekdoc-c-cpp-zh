NVidia has also developed the Address Translation Services (ATS) mechanism that is currently available for Volta devices on IBM Power 9 systems using NVLink. ATS allows a GPU to have full access to the system memory (not just the managed one), amazingly making the following code feasible:

```
int *data = new int[N];
kernel<<<grid, block>>>(data, N);
```

Support for this feature can be checked through the pageableMemoryAccessUseHostPageTables field of the cudaDeviceProp structure:

```
cudaDeviceProp pr;
cudaGetDeviceProperties(&pr, 0);
cout << "Access to host memory " << pr.
pageableMemoryAccessUseHostPageTables << endl;
```

# 6.7.5 Asynchronous execution and streams: overlapping GPU memory transfers and more

As a general guideline, memory transfers between the host and the device should only take place when absolutely necessary. Contemporary GPUs are equipped with gigabytes of global memory that can be used to preserve intermediate data between the successive invocations of different kernels. The term kernel fusion is used to refer to the approach of replacing multiple kernel invocations by a single one in an attempt to minimize data transfers. However, register file and shared memory restrictions may prevent the creation of a single kernel as a replacement to others (see Section 6.7.1). Factorizing the algorithm in disjoint kernels is still doable and with small performance (if at all) penalties as long as the program data do not traverse the PCIe bus before/after every kernel invocation.

Alternatively, one could “hide” the cost of memory transfers by overlapping them with kernel execution. A stream is a sequence of commands (including device memory copies, memory setting, and kernel invocations) that are executed in order. A CUDA program can explicitly control device-level concurrency by managing streams. Each stream will execute sequentially, but the commands from different streams (with commands possibly deposited by different host threads) can be issued concurrently. Thus, the relative execution order of commands residing in different streams is unknown. Execution is course influenced by the availability – or not – of the resources needed: if one tries to execute concurrently two kernels that, combined, require more than the total available device memory, the allocation directive for one of them will fail.

Streams are represented by the cudaStream_t type. There is a default stream (a.k.a. the NULL stream) associated with all the requests that have no stream reference attached.

By default, nvcc generates code that will use the NULL stream regardless of the number of threads running on the host. There is an option to create one stream for each of the host threads by using the “--default-stream per-thread” switch