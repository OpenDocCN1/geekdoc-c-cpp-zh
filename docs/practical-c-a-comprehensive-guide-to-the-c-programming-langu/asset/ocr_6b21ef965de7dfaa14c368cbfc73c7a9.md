```
// create memory buffer
cl_mem input_mem = clCreateBuffer(context, CL_MEM_READ_ONLY |
CL_MEM_COPY_HOST_PTR, img_size, image, &ret);
unsigned char* output = malloc(sizeof(unsigned char) * img_size);
cl_mem output_mem = clCreateBuffer(context, CL_MEM_WRITE_ONLY, img_size, NULL,
&ret);

// create kernel program from source
cl_program program = clCreateProgramWithSource(context, 1, (const char **)&source, NULL,
&ret);
ret = clBuildProgram(program, 1, &device_id, NULL, NULL, NULL);
cl_kernel kernel = clCreateKernel(program, "invert", &ret);

// set kernel arguments
ret = clSetKernelArg(kernel, 0, sizeof(cl_mem), (void *)&input_mem);
ret = clSetKernelArg(kernel, 1, sizeof(cl_mem), (void *)&output_mem);
unsigned int count = img_size;
ret = clSetKernelArg(kernel, 2, sizeof(unsigned int), (void *)&count);

// execute the kernel
size_t global_item_size = img_size;
size_t local_item_size = 1;
ret = clEnqueueNDRangeKernel(command_queue, kernel, 1, NULL, &global_item_size,
&local_item_size, 0, NULL, NULL);

// transfer result back to host
ret = clEnqueueReadBuffer(command_queue, output_mem, CL_TRUE, 0, img_size, output, 0,
NULL, NULL);

// cleanup
ret = clFlush(command_queue);
ret = clFinish(command_queue);
ret = clReleaseKernel(kernel);
ret = clReleaseProgram(program);
ret = clReleaseMemObject(input_mem);
ret = clReleaseMemObject(output_mem);
```