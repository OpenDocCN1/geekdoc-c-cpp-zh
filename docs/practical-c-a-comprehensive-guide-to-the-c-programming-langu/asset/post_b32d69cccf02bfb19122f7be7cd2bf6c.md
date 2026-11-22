
```c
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

clReleaseMemObject(inputMem);
clReleaseMemObject(outputMem);
clReleaseProgram(program);
clReleaseKernel(kernel);
clReleaseCommandQueue(queue);
clReleaseContext(context);

return 0;
}
```

Let's break down the code:

- 1. We include the OpenCL header file and the standard I/O and standard lib header files for `printf` and `malloc`.
- 2. We define the OpenCL kernel as a constant character string. The kernel is a function that is executed on the OpenCL device. It takes in an input array of numbers and an output array, and checks if each number is prime.
- 3. In the `main` function, we first define the count of numbers and allocate memory for the input and output arrays. We then initialize the input array with numbers from 1 to count.
- 4. We get the platform ID and the device ID, create a context and a command queue, and create memory buffers for the input and output arrays.
- 5. We create and build the OpenCL program from the source code of the kernel, and create the kernel from the program.
- 6. We set the arguments for the kernel. The arguments are the memory buffers we created earlier and the count of numbers.
- 7. We define the global work size as the count of numbers. This is the total number of work items (threads) that will execute the kernel.
- 8. We enqueue the kernel for execution. This means we are adding it to the command queue for it to be executed on the device.
- 9. We read the result back into the output array. This is done using a read buffer command, which reads data from the buffer on the device to the host memory.
- 10. We print the prime numbers using `printf`.
- 11. Finally, we clean up by freeing the memory allocated for the input and output arrays and releasing the memory objects, program, kernel, command queue, and context. This is important to free up resources.

Please note that this is a simplified example and does not include optimizations that would be necessary for larger number ranges. Also, the printing of the prime numbers is done on the host side after the result is read back from the device. In a real-world application, you might want to handle the results directly on the device to avoid the overhead of transferring data back to the host.

## 3.15.8 IMAGE PROCESSING WITH OPENCL

In this chapter, we will demonstrate how to perform a simple graphics operation using OpenCL in the C language. The task at hand will be to take an image, invert its colors using OpenCL, and write the result to a new image file.

We will be using the STB Image Library for loading and saving images in our application. To accomplish this, you need to include the "stb_image.h" and "stb_image_write.h" headers in your project. These are header-only libraries that you can download from the [STB library GitHub page](https://github.com/nothings/stb).

### The Code

Here is the complete C code that performs this operation:

### C:

```c
#include <stdio.h>
#include <stdlib.h>
#include <CL/cl.h>
#include <math.h>

#define STB_IMAGE_IMPLEMENTATION
#include <stb_image.h>

#define STB_IMAGE_WRITE_IMPLEMENTATION
#include <stb_image_write.h>

// OpenCL kernel which invert the image colors
const char *source =
    "__kernel void invert("
    "    __global unsigned char* input,"
    "    __global unsigned char* output,"
    "    const unsigned int count)"
    "{" 
    "    int i = get_global_id(0);"
    "    if (i < count)"
    "        output[i] = 255 - input[i];"
    "}";

int main() {
    // load image
    int width, height, bpp;
    unsigned char* image = stbi_load("input.png", &width, &height, &bpp, 3);

    if(image == NULL) {
        printf("Error in loading the image\n");
        exit(1);
    }

    size_t img_size = width * height * bpp;

    // setup device, context, command queue...
    cl_platform_id platform_id;
    cl_device_id device_id;
    cl_uint ret_num_devices;
    cl_int ret_num_platforms;
    cl_int ret = clGetPlatformIDs(1, &platform_id, &ret_num_platforms);
    ret = clGetDeviceIDs(platform_id, CL_DEVICE_TYPE_DEFAULT, 1, &device_id,
                         &ret_num_devices);

    cl_context context = clCreateContext(NULL, 1, &device_id, NULL, NULL, &ret);
    cl_command_queue command_queue = clCreateCommandQueue(context, device_id, 0, &ret);

    // create memory buffer
    cl_mem input_mem = clCreateBuffer(context, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR, img_size, image, &ret);
    unsigned char* output = malloc(sizeof(unsigned char) * img_size);
    cl_mem output_mem = clCreateBuffer(context, CL_MEM_WRITE_ONLY, img_size, NULL, &ret);

    // create kernel program from source
    cl_program program = clCreateProgramWithSource(context, 1, (const char **)&source, NULL, &ret);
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

    ret = clReleaseCommandQueue(command_queue);
    ret = clReleaseContext(context);

    // save the output image
    stbi_write_png("output.png", width, height, bpp, output, bpp * width);

    free(output);
    stbi_image_free(image);

    return 0;
}
```

This program first loads an image "input.png" and gets its width, height, and bytes-per-pixel (bpp). Then, it sets up the OpenCL platform and device, creates an OpenCL context, and a command queue.

It creates memory buffers in the device for the input and output images. It then creates an OpenCL program from a source string, which defines a kernel that inverts the colors of the image. This program is built and the kernel is created from the program.

The kernel arguments are set to the input and output buffers and the size of the image in bytes. The kernel is then enqueued to the command queue, along with the number of work items, which is equal to the size of the image in bytes.

After the kernel has finished execution, the result is read back into the host memory from the output buffer. Finally, the program cleans up by releasing the kernel, program, memory buffers, command queue, and context, and writes the output image to "output.png".

This simple graphics operation demonstrates the power and flexibility of OpenCL for image processing tasks. In the following chapters, we will explore more advanced techniques and use cases of OpenCL in graphics programming.
