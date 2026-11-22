```
cl_mem outputMem = clCreateBuffer(context, CL_MEM_WRITE_ONLY, sizeof(int) * count,
NULL, NULL);

// Create the program
cl_program program = clCreateProgramWithSource(context, 1, (const char **)&kernelSource,
NULL, NULL);

// Build the program
clBuildProgram(program, 1, &deviceId, NULL, NULL, NULL);

// Create the kernel
cl_kernel kernel = clCreateKernel(program, "primeNumbers", NULL);

// Set the kernel arguments
clSetKernelArg(kernel, 0, sizeof(cl_mem), (void *)&inputMem);
clSetKernelArg(kernel, 1, sizeof(cl_mem), (void *)&outputMem);
clSetKernelArg(kernel, 2, sizeof(int), (void *)&count);

// Define the global work size
size_t globalWorkSize = count;

// Enqueue the kernel for execution
clEnqueueNDRangeKernel(queue, kernel, 1, NULL, &globalWorkSize, NULL, 0, NULL, NULL);

// Read the result back into the output array
clEnqueueReadBuffer(queue, outputMem, CL_TRUE, 0, sizeof(int) * count, output, 0, NULL,
NULL);

// Print the prime numbers
for (int i = 0; i < count; i++) {
if (output[i] == 1) {
printf("%d is a prime number.\n", input[i]);
}
}

// Clean up
free(input);
free(output);
```