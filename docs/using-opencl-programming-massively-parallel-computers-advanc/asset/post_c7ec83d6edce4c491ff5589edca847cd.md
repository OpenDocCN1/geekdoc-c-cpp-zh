
[20] http://developer.apple.com/library/mac/#documentation/GraphicsImaging/Reference/CGL_OpenGL/Reference/reference.html#//apple_ref/c/func/CGLGetCurrentContext. 2011.

[21] Pat Brown, Chris Frazier, Jon Leech, editor. The OpenGL Graphics System: A Specification (Version 4.2 (Core Profile) – August 8, 2011). The Khronos Group Inc. 2011.

[22] Sean Luke. Essentials of Metaheuristics. Lulu, 2009. Available for free at http://cs.gmu.edu/~sean/book/metaheuristics/.

[23] J.H.Holland. Adaptation in Natural and Artificial Systems. University of Michigan Press, 1975.

[24] D.E.Goldberg. Genetic Algorithms in Search, Optimization, and Machine Learning. Addison-Wesley Publishing Company, 1989.

[25] Z.Michalewicz. Genetic algorithms + data structures = evolution programs (3rd ed.). Springer-Verlag, London, UK, 1996.

[26] Lenore Blum, Manuel Blum, and Mike Shub. A simple unpredictable pseudo-random number generator. SIAM J. Comput., 15(2):364–383, 1986.

[27] NVIDIA Corporation. CUDA 4.0 Release Notes. NVIDIA Corporation, May 2011.

[28] NVIDIA Corporation. CUDA Programming Guide, ver: 4.0. NVIDIA Corporation, May 2011.

[29] CUDA User Manual, ver: 4.0. NVIDIA Corporation, May 2011.

[30] E. Kandrot, J. Sanders. CUDA by Example: An Introduction to General-Purpose GPU Programming. NVIDIA Corporation, 2011.

[31] http://hpcwire.com/. May 2010.

[32] VNatoll. Top 10 Objections to GPU Computing Reconsidered. HPCwire, June 9 2011.

[33] I.Foster. Designing and Building Parallel Programs. Addison-Wesley Publishing Company, 1994.

## Index

### Symbols

- __FILE__, viii
- __device__, 260
- __global__, 256, 257, 262
- __CL_ENABLE_EXCEPTIONS, 53, 114, 128, 197
- __CL_USER_OVERRIDE_ERROR_STRINGS, 54
- attribute__, 191
- device__, 259
- global__, 253, 256, 259
- host__, 259
- __kernel, viii, 81, 90

### A

- Albert Einstein, vii
- AMD, 39
- application
  - in OpenCL, 32
  - OpenCL example, 106
- atomic_inc, 99

### B

- barrier, 8, 73, 74, 95, 192, 233
  - OpenMP 8
- barrier, 94, 95, 160, 192, 232–234
- Blender, viii
- blockDim, 256
- blockDim, 256
- blockIdx, 256
- blockDim, 256
- broadcast
  - MPI, 2
- Buffer Object, 32
- build log, 107

### C

- calloc, 252
- Cartesian, 2
- CGM, 15, 19, 20, 24–26, 122, 139, 142, 169–171, 173, 177–182, 274
- chromosome, 221

### cl... constants:

- ... __khr_fp64, 153
- ... __khr_gl_sharing, 195, 201

### cl... functions:

- ... BuildProgram, 85, 106, 109, 137, 157, 282
- ... CreateBuffer, 75, 112, 127, 135, 282
- ... CreateCommandQueue, 56, 110, 134
- ... CreateContext, 46, 106
- ... CreateContextFromType, 45, 47, 104, 134
- ... CreateKernel, 87, 137
- ... CreateKernelFromIL, 87, 208, 209
- ... CreateKernelsInProgram, 86, 87
- ... CreateProgramWithBinary, 106–108
- ... CreateProgramWithSource, 82, 106, 137, 281
- ... EnqueueAcquireGLObjects, 213–215
- ... EnqueueCopyBuffer, 78, 79
- ... EnqueueNDRangeKernel, 67, 112, 137, 159, 160, 283
- ... EnqueueReadBuffer, 77–79, 112, 127, 139, 284
- ... EnqueueReleaseGLObjects, 214
- ... EnqueueTask, 57, 80, 70
- ... EnqueueWriteBuffer, 77–79, 135
- ... Finish, 60, 61, 139
- ... FinishAll, 284
- ... flush, 40
- ... GetContextInfo, 47, 134, 282
- ... GetDeviceIds, 37, 106
- ... GetDeviceInfo, 39, 104, 108, 148, 149
- ... GetEventProfilingInfo, 62
- ... GetExtensionFunctionAddress, 150, 151
- ... GetExtensionFunctionAddressForPlatform, 150
- ... GetKernelInfo, 86, 87
- ... GetPlatformIDs, viii, 35, 45, 104, 106, 133
- ... GetPlatformInfo, 35, 36, 148
- ... GetProgramBuildInfo, 107, 282
- ... GetProgramInfo, 106, 109
- ... ReleaseCommandQueue, 113
- ... ReleaseContext, 113
- ... ReleaseEvent, 176
- ... ReleaseKernel, 113, 139
- ... ReleaseMemObject, 112, 139
- ... ReleaseProgram, 113, 139
- ... RetainEvent, 176
- ... SetKernelArg, 88, 106, 112, 137, 282
- ... WaitForEvents, 63

### cl... types:

- ... context properties, 45, 47, 201
- ... device type, 37, 43
- ... int32, 92
- ... int4, 92
- ... mem, 209
- ... profiling info, 61

### cl... constants:

- ... NullRange, 68

### cl... functions:

- ... Buffer, 76
- ... Buffer::Buffer, 76
- ... BufferGL, 208
- ... BufferGL::BufferGL, 209
- ... CommandQueue, 56
- ... CommandQueue::CommandQueue, 56
- ... CommandQueue::enqueueAcquireGLObjects, 213–215
- ... CommandQueue::enqueueCopyBuffer, 79
- ... CommandQueue::enqueueNDRangeKernel, 67
- ... CommandQueue::enqueueReadBuffer, 78, 79
- ... CommandQueue::enqueueReleaseGLObjects, 214
- ... CommandQueue::enqueueTask, 57, 59
- ... CommandQueue::enqueueWriteBuffer, 78, 79
- ... CommandQueue::finish, 60, 61
- ... CommandQueue::flush, 60
- ... Context::Context, 49
- ... Context::getInfo, 49, 50
- ... Device::getInfo, 41, 148, 149, 166
- ... Event::getProfilingInfo, 63
- ... Event::setCallback, 175
- ... Event::wait, 63
- ... Kernel::getInfo, 86, 87
- ... Kernel::setArg, 88
- ... KernelFunctor::KernelFunctor, 166
- ... KernelFunctor::getInfo, 40
- ... Platform::getDevices, 41
- ... Platform::getInfo, viii, 40, 148
- ... Program, 82
- ... Program::build, 85
- ... Program::createKernels, 86, 87
- ... Program::Program, 82
- ... Queue::enqueueTask, 70

### cl... types:

- ... KernelFunctor, 88, 166
- ... Platform, 40
- ... Program, 40
- ... Program::Sources, 82
- ... Source, 128

### cl:... variables:

- ... KernelFunctor, 236

### CL...

- ... CONTEXT_DESTRUCTOR_CALLBACK, 175
- ... DEVICE_DOUBLE_FP_CONFIG, 91, 166
- ... DEVICE_EXTENSIONS, 149
- ... DEVICE_MAX_WORK_ITEM_DIMENSIONS, 65
- ... DEVICE_NOT_FOUND, 53
- ... DEVICE_TYPE_ACCELERATOR, 43–45, 48
- ... DEVICE_TYPE_ALL, 40, 43, 45, 48, 201
- ... DEVICE_TYPE_CPU, 43, 48
- ... DEVICE_TYPE_CUSTOM, 43, 48, 201
- ... DEVICE_TYPE_DEFAULT, 43, 48, 201
- ... DEVICE_TYPE_GPU, 43–45, 134, 201
- ... INVALID_CONTEXT, 50
- ... MEM_ALLOC_HOST_PTR, 77
- ... MEM_COPY_HOST_NO_ACCESS, 77
- ... MEM_COPY_HOST_PTR, 77, 112, 135, 282
- ... MEM_COPY_HOST_READ_ONLY, 77
- ... MEM_COPY_HOST_WRITE_ONLY, 77
- ... MEM_HOST_NO_ACCESS, 77, 112, 135
- ... MEM_HOST_READ_ONLY, 77
- ... MEM_USE_HOST_PTR, 77
- ... MEM_WRITE_ONLY, 112, 135
- ... MEM_WRITE_ONLY, 77
- ... OUT_OF_HOST_MEMORY, 50
- ... OUT_OF_RESOURCES, 50
- ... PLATFORM_EXTENSIONS, 36, 148, 149
- ... PLATFORM_PROFILE, 36
- ... PLATFORM_VERSION, 36
- ... PLATFORM_VENDOR, 109
- ... PROGRAM_BINARY_SIZES, 109
- ... PROGRAM_BUILD_LOG, 282
- ... QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE, 58
- ... CL_PROFILING_ENABLE, 62
- ... RUNNING, 175
- ... SUBMITTED, 175
- ... SUCCESS, 50
- ... TRUE, 139

### CL... variables:

- ... DEVICE_TYPE_ACCELERATOR, 38
- ... DEVICE_TYPE_ALL, 37
- ... DEVICE_TYPE_CPU, 37
- ... DEVICE_TYPE_CUSTOM, 38
- ... DEVICE_TYPE_DEFAULT, 38
- ... DEVICE_TYPE_GPU, 38

### CLK...

- ... GLOBAL_MEM_FENCE, 95
- ... LOCAL_MEM_FENCE, 95
- Command_55
- CommandQueue, 55
- command-queue, 41, 55
- communication, 1, 3, 11, 22, 99, 269, 271–274, 277, 282

- compute capability, 247
- consistency, 73, 74, 95
- Context, 41
- context, 41
- CPU, ... constants:
  - ... COMPILER_OPTIONS, 158
  - ... MAX_COMPUTE_UNITS, 158
- crossover, 222
- CU ... LAUNCH_PARAM_BUFFER_POINTER, 266
  - ... LAUNCH_PARAM_BUFFER_SIZE, 266
  - ... LAUNCH_PARAM_END, 266
- cubin, 262
- CUDA, vii, 13, 15, 24, 88, 171, 181, 182, 236, 244–249, 251, 253–256, 259–264, 282
  - blockDim, 256, 258, 259
  - blockIdx, 256
  - compute capability, 247
  - deviceQuery, 247
  - threadIdx, 256
- CUDA, ... constants:
  - ... ERROR_NOT_FOUND, 265
  - ... ERROR_NOT_INITIALIZED, 265
- cudacc, 262
- cudaErrorMemoryAllocation, 252
- cudaGetDeviceProperties, 247
- cudaGetErrorString, 260
- cudaGetLastError, 261
- cudaMalloc, 252, 260
- cudaMemcpy, 252, 253
- cudaMemcpyDeviceToDevice, 253
- cudaMemcpyDeviceToHost, 253, 260
- cudaMemcpyHostToDevice, 253
- cudaMemcpyHostToHost, 253
- cudaSetAllocError, 261
- cudaSuccess, 252
- cutilSafeCall, 261

### D

- Data Parallel Programming Model, 65
- decode, 221
- device memory, 72
- deviceQuery, 247
- dim3, 254, 256
- double, 166, 248

### E

- EMBEDDED_PROFILE, 36
- event, 58
- event wait list, 58

### F

- finish, 179
- fitness function, 222
- float, 248
- FORTRAN, 1, 3, 4
- FPGA, vii
- FULL_PROFILE, 36

### G

- gcc, 262
- get_global_id, 65, 66, 68, 106, 136, 280
- get_global_offset, 66
- get_global_size, 66
- get_group_id, 66
- get_local_id, 65, 66, 68
- get_local_size, 66
- get_num_groups, 66
- get_work_dim, 67
- gl, ... functions:
  - ... BindBuffer, 196, 199, 206, 219
  - ... BindTexture, 206, 207, 216, 220
  - ... BufferData, 196, 200, 206
  - ... ClearColor, 200
  - ... DeleteBuffers, 196, 200, 219
  - ... DeleteTextures, 220
  - ... Enable, 200
  - ... Finish, 219
  - ... Flush, 214
  - ... GenBuffers, 196, 199, 206
  - ... GenTextures, 206, 207
  - ... LoadIdentity, 200, 201
  - ... MatrixMode, 200, 201
  - ... Ortho, 200, 201
  - ... PixelStore, 206, 207
  - ... TexParameteri, 207
  - ... TexSubImage2D, 216, 217
  - ... Viewport, 200, 201
- GL, ... constants:
  - ... ARRAY_BUFFER, 206
  - ... LINEAR, 207
  - ... NEAREST, 207
  - ... RGBA, 207
  - ... UNSIGNED_BYTE, 208
- Global ID, 26
- gridDim, 265

### H

- HPC, vii
- HPCwire, 275

### I

- individual, 222
