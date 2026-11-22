```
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

    cl_context context = clCreateContext( NULL, 1, &device_id, NULL, NULL, &ret);
    cl_command_queue command_queue = clCreateCommandQueue(context, device_id, 0, &ret);
```