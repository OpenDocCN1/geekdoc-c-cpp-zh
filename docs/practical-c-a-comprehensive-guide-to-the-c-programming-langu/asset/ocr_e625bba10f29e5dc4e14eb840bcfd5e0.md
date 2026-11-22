```
int main(void)
{
    int N = 1 << 5; // define size of the matrix, 32 x 32
    float *A, *B, *C;
    float *d_A, *d_B, *d_C;
    // Allocate memory on the CPU (host)
    A = (float *)malloc(N*N*sizeof(float));
    B = (float *)malloc(N*N*sizeof(float));
    C = (float *)malloc(N*N*sizeof(float));
    // Initialize matrices A and B
    for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
    {
        A[i * N + j] = (float) rand() / RAND_MAX;
        B[i * N + j] = (float) rand() / RAND_MAX;
    }
    // Allocate memory on the GPU (device)
    cudaMalloc((void **)&d_A, N*N*sizeof(float));
    cudaMalloc((void **)&d_B, N*N*sizeof(float));
    cudaMalloc((void **)&d_C, N*N*sizeof(float));
    // Copy matrices A and B from the host (CPU) to the device (GPU)
    cudaMemcpy(d_A, A, N*N*sizeof(float), cudaMemcpyHostToDevice);
    cudaMemcpy(d_B, B, N*N*sizeof(float), cudaMemcpyHostToDevice);
    // Define the number of blocks and threads/block
    dim3 threadsPerBlock(N, N);
    dim3 numBlocks(1, 1);
    matrixMulCUDA<<<numBlocks, threadsPerBlock>>>(d_C, d_A, d_B, N);
    // Wait for GPU to finish before accessing on host
    cudaDeviceSynchronize();
}
```