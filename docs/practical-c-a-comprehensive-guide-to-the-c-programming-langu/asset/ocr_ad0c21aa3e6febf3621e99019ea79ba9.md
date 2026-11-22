```
int main() {
// Define the size of the matrices (N x N)
unsigned int N = 10000;

// Allocate memory for the matrices
float *A = (float *)malloc(sizeof(float) * N * N);
float *B = (float *)malloc(sizeof(float) * N * N);
float *C = (float *)malloc(sizeof(float) * N * N);

// Initialize the matrices
for (unsigned int i = 0; i < N * N; i++) {
A[i] = i;
B[i] = i;
}

// Get the platform ID
cl_platform_id platformId = NULL;
clGetPlatformIDs(1, &platformId, NULL);

// Get the device ID
cl_device_id deviceId = NULL;
clGetDeviceIDs(platformId, CL_DEVICE_TYPE_DEFAULT, 1, &deviceId, NULL);

// Create a context
cl_context context = clCreateContext(NULL, 1, &deviceId, NULL, NULL, NULL);

// Create a command queue
//command_queue queue = clCreateCommandQueue(context, deviceId, 0, NULL);

// Create the memory buffers
cl_mem AMem = clCreateBuffer(context, CL_MEM_READ_ONLY |
CL_MEM_COPY_HOST_PTR, sizeof(float) * N * N, A, NULL);
cl_mem BMem = clCreateBuffer(context, CL_MEM_READ_ONLY |
CL_MEM_COPY_HOST_PTR, sizeof(float) * N * N, B, NULL);
cl_mem CMem = clCreateBuffer(context, CL_MEM_WRITE_ONLY, sizeof(float) * N * N,
NULL, NULL);
```