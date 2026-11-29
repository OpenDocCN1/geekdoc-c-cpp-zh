| Variable | Description |
| :--- | :--- |
| threadIdx | 3-dimensional thread index inside the block. |
| blockDim | 3-dimensional size of the block |
| blockIdx | 3-dimensional block index inside the grid |
| gridDim | 3-dimensional grid size |

```
__global__ void saxpy(float *dev, float *a, float *devx, float *devy){
int i = threadIdx.x;
dev[i] = a * devx[i] + dev[i];
}
```

The most notable C extension is __global__, mentioned earlier in this section. The other one is the threadIdx variable, which in this scope is predefined. It contains the index number of each particular thread. In the case of vector size 8, the first thread ID has number 0 and the last one has number 7. Indexing of threads can be done using the dim3 type, so the whole index is 3-dimensional, with the fields of {x,y,z}. Each of these fields denotes the thread index in one dimension of the block. The maximal dimensions of the block used for calculation are stored in blockDim (also of type dim3).

Besides the threadIdx variable, there are a few other predefined variables, which exists in the scope of kernel function. They are collected in table A.4. Although the grid is described by a 3-dimensional variable, the device limits cause the size of the grid to be at most two dimensional. The last field, z, has just the value of 1.

The data index calculation is simple, as in line 20 of the listing A.1. Each vector element is processed in its own thread, and the thread index number is the same as the corresponding index of the vector element. For bigger problems, this is not sufficient. The threads inside the different blocks must also use other predefined variables, because the numbering with threadIdx is the same for each block and always starts from 0. Therefore, the proper data index is calculated form the general formula:

dataindex = threadidx + blockidx x blockDim (A.1)

In the case of one-dimensional data laid over the x-axis (which is often default), the x-field should be used and the formula becomes: threadIdx.x + blockIdx.x * blockDim.x. This gives the exact index number for each element of the long vector after a split into several blocks. For other runtime configurations, other formulas should be used; see section A.2.2.

The kernel function for SAXPY calculation has one serious flaw. It is far too simple to be operational without errors. Simplicity here is a bad thing, because there is no control of the data limits. In some circumstances, this function can write data beyond the allowed range by using too big an index value. Therefore, a valid function has to check if the index value does not exceed the allowed range stored and passed in by n: