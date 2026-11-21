```
int pitch = 0;
unsigned int *h_res;
unsigned int *d_res;
////////////////////////////////////////////////
extern "C" void CUDAMemCleanup ()
{
    CUDA_CHECK_RETURN (cudaFreeHost (h_res));
    CUDA_CHECK_RETURN (cudaFree (d_res));
}
////////////////////////////////////////////////
extern "C" unsigned int *CUDAMemSetup (int maxResX, int maxResY)
{
    CUDA_CHECK_RETURN (cudaMallocPitch ((void **) &d_res, (size_t *) &
pitch, maxResX * sizeof (unsigned), maxResY));
    CUDA_CHECK_RETURN (cudaHostAlloc (&h_res, maxResY * pitch,
    cudaHostAllocMapped));
    return h_res;
}
////////////////////////////////////////////////
// Host front-end function that allocates the memory and launches
// the GPU kernel
extern "C" void hostFE (double upperX, double upperY, double lowerX,
    double lowerY, int *resX, int *resY, unsigned int **pixels, int *
    currpitch, int MAXITER)
{
    int blockX, blockY;
    blocksX = (int) cell (resX * 1.0/ BLOCK_SIDE);
    blocksY = (int) cell (resY * 1.0/ BLOCK_SIDE);
    dim3 block (BLOCK_SIDE, BLOCK_SIDE);
    dim3 grid (blocksX, blocksY);
    int ptc = 32;
    while (ptc < resX * sizeof (unsigned))
        ptc *= 32;
    double stepX = (lowerX - upperX) / resX;
    double stepY = (upperY - lowerY) / resY;
    // launch GPU kernel
    mandelKernel <<< grid, block >>> (d_res, upperX, upperY, stepX,
        stepY, resX, resY, ptc, MAXITER);
    // get the results
    CUDA_CHECK_RETURN (cudaMemcpy (h_res, d_res, resY * ptc,
        cudaMemcpyDeviceToHost));
    *pixels = h_res;
    *currpitch = ptc;
}
```