```
// Create the program
cl_program program = clCreateProgramWithSource(context, 1, (const char **)&kernelSource,
NULL, NULL);

// Build the program
clBuildProgram(program, 1, &deviceId, NULL, NULL, NULL);

// Create the kernel
cl_kernel kernel = clCreateKernel(program, "matMul", NULL);

// Set the kernel arguments
clSetKernelArg(kernel, 0, sizeof(cl_mem), (void *)&AMem);
clSetKernelArg(kernel, 1, sizeof(cl_mem), (void *)&BMem);
clSetKernelArg(kernel, 2, sizeof(cl_mem), (void
*)&CMem);
clSetKernelArg(kernel, 3, sizeof(unsigned int), (void *)&N);

// Define the global work size
size_t globalWorkSize[2] = {N, N};

// Enqueue the kernel for execution
clEnqueueNDRangeKernel(queue, kernel, 2, NULL, globalWorkSize, NULL, 0, NULL, NULL);

// Read the result back into the C array
clEnqueueReadBuffer(queue, CMem, CL_TRUE, 0, sizeof(float) * N * N, C, 0, NULL, NULL);

// Print the first 10 results
for (unsigned int i = 0; i < 10; i++) {
printf("C[%d] = %f\n", i, C[i]);
}

// Clean up
free(A);
free(B);
free(C);
clReleaseMemObject(AMem);
clReleaseMemObject(BMem);
```