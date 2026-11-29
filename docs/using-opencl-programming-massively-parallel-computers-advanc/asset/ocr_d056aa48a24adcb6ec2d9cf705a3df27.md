```
// fill vectors with some usable values
void initializeHostData(float* a, float *x, float *y, int n) {
"a = 1.0f; // for example
for (int i = 0; i < n; i++) x [i] = y [i] = (float)i; // 0.0, 1.0, 2.0, 3.0,...
}

// print results to stdout
void printResults(float *x, int n) {
for (int i = 0; i < n; i++) printf("%8.3f", x [i]);
printf("\n");
}

// cuda kernel
__global__ void saxpy(float *z, float a, float *x, float *y, int n) {
int i = threadIdx.x;
z [i] = a * x [i] + y [i];
}

int main(int argc, char **argv){
float *hostX, *hostY, *hostZ; // host-allocated vectors
float *devX, *devY, *devZ; // vectors allocated on GPU
float a; // Scale variable on host
int n; // vector size
int mem; // memory size in bytes

n = 8; // 8 elements in each vector
mem = sizeof(float) * n; // each could take 32 or 64 bytes
// ...depending of architecture

// allocate memory on host, all data are CPU-visible
hostX = (float*)malloc(mem);
hostY = (float*)malloc(mem);
hostZ = (float*)malloc(mem);
initializeHostData(&a, hostX, hostY, n);

// allocate memory on GPU for vectors,
// only pointers to data are CPU-visible, not data itself
cudaMalloc((void**)&devX, mem);
cudaMalloc((void**)&devY, mem);
cudaMalloc((void**)&devZ, mem);
// copy data from CPU-vectors to GPU memory
cudaMemcpy(devX, hostX, mem, cudaMemcpyHostToDevice);
cudaMemcpy(devY, hostY, mem, cudaMemcpyHostToDevice);
// launch saxpy calculation by invoking CUDA kernel on GPU device
saxpy <<< 1, n >>> (devZ, a, devX, devY, n);
// copy calculated vector devZ back to CPU accessible vector hostZ
cudaMemcpy(hostZ, devZ, mem, cudaMemcpyDeviceToHost);
// print results
printResults(hostZ, n);
// release allocated memory
free(hostX); free(hostY); free(hostZ);
// print results
printResults(hostZ, n);
// release allocated memory
free(hostX); free(hostY); free(hostZ);

```