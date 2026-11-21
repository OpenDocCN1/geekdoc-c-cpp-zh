```
```cpp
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
                                      // take place (IN
```
```

The first four parameters' semantics are identical to the ones in cudaGraphAddKernelNode. The last one, in the form of a pointer to a cudaMemcpy3DParms instance, specifies the transfer details:

```
```cpp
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
```

The source of the transfer can be specified with either srcArray or srcPtr. The same rule applies for the destination. Given that cudaArray's purpose is for providing access to texture data, we can just utilize the *Ptr parameters only.

cudaMemcpy3DParms has a slew of structure fields that makes it tedious to use. To avoid overcomplicating things, CUDA provides a set of make_* functions for creating the structure instances needed:

```
```cpp
// Returns a cudaPitchedPtr structure , initialized according to ^
// passed parameters
static __inline__ __host__
struct cudaPitchedPtr make_cudaPitchedPtr(
    void *ptr,               // Pointer to memory (IN)
    size_t p,                // Pitch of allocated memory in bytes (IN)
    size_t xsz,              // Logical width of allocation in elements (IN)
    size_t ysz);             // Logical height of allocation in elements (IN)
//********************************************************************************
// Returns a cudaPos instance for specifying a location offset in 1D~
// . 2D and 3D arrays
static __inline__ __host__
struct cudaPos make_cudaPos(
    size_t x,                // Offsets in the x, y and z dimensions (IN)
    size_t y,
```
```