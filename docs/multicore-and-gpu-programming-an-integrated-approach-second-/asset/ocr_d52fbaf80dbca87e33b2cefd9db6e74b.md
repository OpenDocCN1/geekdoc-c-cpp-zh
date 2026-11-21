are a multiple of the warp size. To ensure the second requirement, the cudaMallocPitch() function can be used:

```
cudaError_t cudaMallocPitch(
    void **devPtr,    // Address of allocated memory (OUT)
    size_t *pitch,    // Actual size of row in bytes (OUT)
    size_t width,     // Requested table width in bytes (IN)
    size_t height);   // Requested table height in rows (IN)
```

The pitch parameter, which is returned upon a successful allocation, can be used for calculating the offset of individual matrix elements. If for example, the following code segment is executed on the host:

```
int *d_mat, pitch;
cudaMallocPitch((void **)&d_mat, &pitch, 200, 100);
```

then the total device memory allocated would be pitch * 100 bytes. A kernel trying to access d_p elements should receive an additional parameter the pitch value and calculate the address of a matrix element (i, j) using one of the following two alternatives:

```
// (a) Start by getting how many elements are in one row
// Assuming int is the type of each element:
pitch /= sizeof(int); // works only if there is no remainder
...
int *p = d_mat + (i * pitch + i);
// (b) Or without a division that changes the value of pitch by
// casting to a type char:
int *p = (int *)((char *)d_mat + (j*pitch + i*sizeof(int)));
```

However, this is not the end of the story as far as coalesced access to data structures is concerned. There is nothing wrong with defining an Array of Structures (AoS) and passing it as a parameter to a kernel, until it is time to access its members. Alignment and padding may be fine, but when the following kernel is applied to an array of point structures, as the one defined in Listing 6.27:

```
// Euclidean distance calculation
__global__ void distance( point *data, float *dist, int N)
{
    int myId = blockIdx.x * blockDim.x + threadIdx.x; // assuming a 1-D
    D grid of ID blocks
    if (myId >= N) return;
    dist[myId] = sqrt( data[myId].x * data[myId].x + data[myId].y *
    data[myId].y );
}
```

then upon accessing data[myId].x, the threads of a warp will cause the initiation of 16 successive global memory operations (assuming warpSize is 32), since only two structures fit within a 32-byte block. The same goes for the y-part of the formula.