or defining the CUDA_API_PER_THREAD_DEFAULT_STREAM macro before including the CUDA header(s) in the source file:

```
$ nvcc --default-stream per-thread -lpthred src.cu
```

Or:

```
#define CUDA_API_PER_THREAD_DEFAULT_STREAM
#include <cuda.h>
...
```

Explicit use of streams involves the following steps:

+   1. Creation: A stream can be created by a call to the cudaStreamCreate() function:

```
cudaError_t cudaStreamCreate(cudaStream_t * pStream); // Pointer ->
to a new stream identifier
```

+   2. Use: A third version of the execution configuration syntax exists that can enqueue
+   a kernel invocation in a chosen stream:

```
kernelFunction <<< gridDim, blockDim, sharedMem, stream >>> ( <-
list_of_parameters );
```

Additionally, there is a set of asynchronous (i.e., non-blocking) CUDA memory
functions (all having the Async suffix) that accept an additional stream parameter
so that they can be queued in a particular sequence. For example:

```
// Same as cudaMemcpy, with the addition of the cudaStream_t last <-
parameter. If the last parameter is omitted, the command is <-
deposited in the default stream (stream 0)
cudaError_t cudaMemcpyAsync(void *dst,
const void *src,
size_t count,
cudaMemcpyKind kind,
cudaStream_t stream=0);
// Same as cudaMemSet, with the addition of the cudaStream_t last <-
parameter
cudaError_t cudaMemsetAsync(void *devPtr,
int value,
size_t count,
cudaStream_t stream=0);
```

In contrast, cudaMemcpy (but not cudaMemset) is a synchronous/blocking operation
for data exceeding 64 KiB.

+   3. Destruction: A stream can be destroyed via a call to the cudaStreamDestroy()
+   function:

```
cudaError_t cudaStreamDestroy(cudaStream_t stream); // Stream ->
identifier
```