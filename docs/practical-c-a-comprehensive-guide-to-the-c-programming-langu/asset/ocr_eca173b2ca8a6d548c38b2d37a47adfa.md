```
// Create the program
cl_program program = clCreateProgramWithSource(context, 1, (const char **)&kernelSource,
NULL, NULL);

// Build the program
clBuildProgram(program, 1, &deviceId, NULL, NULL, NULL);

// Create the kernel
cl_kernel kernel = clCreateKernel(program, "monteCarloPi", NULL);

// Set the kernel arguments
clSetKernelArg(kernel, 0, sizeof(cl_mem), (void *)&seedMem);
clSetKernelArg(kernel, 1, sizeof(cl_mem), (void *)&countMem);
clSetKernelArg(kernel, 2, sizeof(unsigned int), (void *)&iterationsPerWorkItem);

// Define the global work size
size_t globalWorkSize = numWorkItems;

// Enqueue the kernel for execution
clEnqueueNDRangeKernel(queue, kernel, 1, NULL, &globalWorkSize, NULL, 0, NULL, NULL);

// Read the result back into the count array
clEnqueueReadBuffer(queue, countMem, CL_TRUE, 0, sizeof(unsigned int) * numWorkItems,
count, 0, NULL, NULL);

// Calculate the estimated value of Pi
unsigned int total = 0;
for (unsigned int i = 0; i < numWorkItems; i++) {
    total += count[i];
}
float piEstimate = 4.0f * (float)total / (float)(numWorkItems * iterationsPerWorkItem);

// Print the estimated value of Pi
printf("Estimated value of Pi: %f\n", piEstimate);

// Clean up
free(seed);
free(count);
```