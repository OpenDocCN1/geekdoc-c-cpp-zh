
cudaFreeHost (h_data);
cudaFree (d_data);
cudaDeviceReset ();
...

The program of Listing 6.28 performs a series of varying data size, memory copy operations from the host to the device. The program expects two command-line parameters (read at lines 7 and 8) which are the number of iterations used for averaging the results for each data size and the step used to iterate from data size 0 to data size MAXDATASIZE. Lines 25 and 30 are the essential parts of the instrumentation, enclosing all the commands that are enqueued in the stream used. Line 31 waits for the end event to occur, which effectively translates to the completion of a set of tests for a specific data size.

The above code could be simplified a bit by using “0” in place of the str parameter (on lines 25, 28, and 30), forcing the use of the default stream.

Another mechanism pertaining to synchronization is the callback. A callback is a host function that is called in response to the detection of an event. In terms of expressiveness, a callback is a much more generic – if expensive – mechanism than events. A function that is to be called as a callback must have the following signature:

```
void callback(cudaStream_t stream, // Stream calling the function (← IN)
cudaError_t status, // Error condition (IN)
void *userData); // Pointer to arbitrary data (IN)
```

A function can be registered to be called when all the preceding commands have been completed in a stream by the cudaStreamAddCallback() function:

```
cudaError_t cudaStreamAddCallback(
cudaStream_t stream, // Stream that will ← trigger
cudaStreamCallback_t callback, // the function (IN)
void *userData, // Data to be supplied to the callback (IN)
unsigned int flags); // Should be zero (← reserved
// for future use)
```

The stream operations following the callback will wait for the callback function to return.

A variation of Listing 6.28 using a callback function is shown below:

Listing 6.29: A variation of Listing 6.28, illustrating the use of callback functions.

```
// File : memcpyTestCallback.cu
const int MAXDATASIZE = 1024 * 1024;
// myCallBack (cudaStream_t stream, cudaError_t status, void *userData)
{
    float *t = (float *) userData;
    clock_t x = clock();
    *t = x*1.0/CLOCKS_PER_SEC;
}
// main (int argc, char **argv)
{
    int iter = atoi (argv[1]);
    int step = atoi (argv[2]);
    cudaStream_t str;
    int *h_data, *d_data;
    int i, dataSize;
    cudaStreamCreate(&str);
    cudaMallocHost ((void **) &h_data, sizeof (int) * MAXDATASIZE);
    cudaMalloc ((void **) &d_data, sizeof (int) * MAXDATASIZE);
    for (i = 0; i < MAXDATASIZE; i++)
        h_data[i] = i;
    float t1, t2;
    cudaStreamAddCallback (str, myCallBack, (void *) &t1, 0);
    for (dataSize = 0; dataSize <= MAXDATASIZE; dataSize += step)
    {
        for (i = 0; i < iter; i++)
        {
            cudaMemcpyAsync (d_data, h_data, sizeof (int) * dataSize, cudaMemcpyHostToDevice, str);
        }
        cudaStreamAddCallback (str, myCallBack, (void *) &t2, 0);
        cudaStreamSynchronize(str);
        printf ("%9.6f\n", (int) (dataSize * sizeof (int)), (t2 - t1) / iter);
    }
    cudaStreamDestroy (str);
    cudaFreeHost (h_data);
    cudaFree (d_data);
    cudaDeviceReset ();
}
```

The myCallBack() function of lines 5–10 uses a pointer to float to return the time instance it is called. Two different pointers are specified as callback parameters on lines 27 and 34, allowing us to measure and output a time difference on line 36. Admittedly, the use of the clock() function on line 8 limits the accuracy of the results, but it should be stressed that callback functions should refrain from using CUDA functions.20

## 6.8 Graphs

A CUDA graph is a new way of submitting work to a GPU that consists of describing the operations that need to take place, including memory transfers and kernel launches, in the form of a graph. The graph nodes correspond to the operations and the edges to their dependencies. The benefit of using a CUDA graph is that once the graph is defined, CUDA enables a number of optimizations that are not possible to be implemented otherwise. A CUDA graph can minimize the setup time required to perform a series of computations on a GPU, while maximizing the concurrency by overlapping non-competing or dependent operations. It is an optimization strategy worth considering especially for operations which are repetitive.

Working with a CUDA graph requires three steps:

- 1. **Definition**: Describing the nodes and edges connecting them.
- 2. **Instantiation**: Performing the setup work associated with launching the graph. The result of this step is an *executable graph*.
- 3. **Execution**: An executable graph can be launched into a stream like any other regular operation.

During the definition phase, one can declare the nodes and their dependencies, either separately (nodes followed by edges) or jointly. The node types supported are:

- kernel,
- host function call,
- memory copy,
- memory initialization (e.g., cudaMemset),
- a child graph (graphs can be nested),
- an empty node (placeholder for establishing dependencies).

A graph can be created in two ways:

- **(a)** by using the graph API or
- **(b)** by capturing a stream.

The first method is the most powerful and expressive of the two, but it also requires substantial programmer effort. The second one provides most of the graph benefits with minimum code, but because the graph is implicitly generated, it is typically suboptimal.

### 6.8.1 Creating a graph using the CUDA graph API

A graph object can be constructed via a call to the cudaGraphCreate function:

```
cudaError_t cudaGraphCreate (
 cudaGraph_t *pGraph, // Graph object to be initialized (IN/OUT)
 flags); // Creation flags. Must be 0
```

Nodes and dependencies can be subsequently added by using a set of functions that correspond to the node type, as listed above. For example, adding a kernel node can be done via:

```
// Creates a kernel node and adds it to a graph.
cudaError_t cudaGraphAddKernelNode(
 cudaGraphNode_t *pGraphNode, // Address of node object to be
 // created (IN/OUT)
 cudaGraph_t graph, // Graph object to add the node
 // to (IN)
 const cudaGraphNode_t *pDepend, // Array of pointers to other node
 // objects that correspond to
 // operations that precede this
 // node (IN)
 size_t numDependencies, // Size of pDepend array (IN)
 const cudaKernelNodeParams *params); // Pointer to a structure
 // that specifies how the launch
 // will take place (IN)
```

The most intricate of the parameters required in the last one: the cudaKernelNodeParams structure encapsulates all the information required for a kernel launch, including the execution configuration and the parameter list:

```
struct cudaKernelNodeParams
{
 void* func; // Pointer to kernel function (IN)
 dim3 gridDim; // Grid size (IN)
 dim3 blockDim; // Block size (IN)
 unsigned int sharedMemBytes; // Dynamically allocated shared
 // memory in bytes (IN)
 void **kernelParams; // Pointer to array of pointers. (IN)
 // Each pointer points to one kernel
 // parameter (IN)
 void **extra; // Used in parameter specification.
 // Can be set to NULL (IN)
};
```

For a kernel that requires N parameters, the kernelParams points to an array of N pointers. Each of them points to a memory location from where the corresponding kernel parameter can be retrieved. The size and type of the data stored there are retrieved by CUDA from the kernel's image.

Similarly, adding a memory transfer node can be done with:

```
cudaError_t cudaGraphAddMemcpyNode(
 cudaGraphNode_t *pGraphNode,    // Address of node object to be
                                 // created (IN/OUT)
 cudaGraph_t graph,              // Graph object to add the node
                                 // to (IN)
 const cudaGraphNode_t *pDepend, // Array of pointers to other
                                 // node objects that correspond
                                 // to operations that preceded
                                 // this node (IN)
 size_t numDependencies,         // Size of pDepend array (IN)
 const cudaMemcpy3DParms *pParams, // Pointer to a structure that
                                   // specifies how the transfer will
                                   // take place (IN)
```

The first four parameters' semantics are identical to the ones in cudaGraphAddKernelNode. The last one, in the form of a pointer to a cudaMemcpy3DParms instance, specifies the transfer details:

```
struct cudaMemcpy3DParms {
 cudaArray_t srcArray;    // Source address
 struct cudaPos srcPos;   // Starting position
 struct cudaPitchedPtr srcPtr; // Source address alternative
 cudaArray_t dstArray;    // Destination address
 struct cudaPos dstPos;   // Starting position in destination
 struct cudaPitchedPtr dstPtr; // Destination address alternative
 size_t width;            // Size of memory to transfer
 enum cudaMemcpyKind kind; // Direction of copy
};
```

The source of the transfer can be specified with either srcArray or srcPtr. The same rule applies for the destination. Given that cudaArray's purpose is for providing access to texture data, we can just utilize the *Ptr parameters only.

cudaMemcpy3DParms has a slew of structure fields that makes it tedious to use. To avoid overcomplicating things, CUDA provides a set of make_* functions for creating the structure instances needed:

```
// Returns a cudaPitchedPtr structure, initialized according to
// passed parameters
static __inline__ __host__
struct cudaPitchedPtr make_cudaPitchedPtr(
 void *ptr,               // Pointer to memory (IN)
 size_t p,                // Pitch of allocated memory in bytes (IN)
 size_t xsz,              // Logical width of allocation in elements (IN)
 size_t ysz);             // Logical height of allocation in elements (IN)
//********************************************************************************
// Returns a cudaPos instance for specifying a location offset in 1D, 2D and 3D arrays
static __inline__ __host__
struct cudaPos make_cudaPos(
 size_t x,                // Offsets in the x, y and z dimensions (IN)
 size_t y,
```
