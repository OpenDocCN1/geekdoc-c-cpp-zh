

```
NVCC = nvcc
CC = g++
CUDA_LINK_FLAGS = -rdc=true -arch=compute_75 -code=sm_75
CUDA_COMPILE_FLAGS = -device-c -arch=compute_75 -code=sm_75
CC_COMPILE_FLAGS = -O3 -I/usr/include/openmpi
CC_LINK_FLAGS = -lm -lstdc++ -lmpi -L/usr/lib -lpthread -lmpi_cxx

all : aesMPI aesCUDA aesCUDAStreams

aesMPI : main.o rijndael_host.o rijndael_device.o
	${NVCC} ${CUDA_LINK_FLAGS} ${CC_LINK_FLAGS} $^ -o $@

main.o : main.cpp rijndael.h
	${CC} ${CC_COMPILE_FLAGS} -c main.cpp

rijndael_host.o : rijndael_host.cu rijndael.h rijndael_device.h
	${NVCC} ${CUDA_COMPILE_FLAGS} ${CC_COMPILE_FLAGS} -c rijndael_host.cu

rijndael_device.o : rijndael_device.cu rijndael.h rijndael_device.h
	${NVCC} ${CUDA_COMPILE_FLAGS} ${CC_COMPILE_FLAGS} -c rijndael_device.cu

aesCUDA : aesCUDA.o rijndael_host.o rijndael_device.o
	${NVCC} ${CUDA_LINK_FLAGS} ${CC_LINK_FLAGS} $^ -o $@

aesCUDA.o : aesCUDA.cu rijndael.h
	${NVCC} ${CUDA_COMPILE_FLAGS} ${CC_COMPILE_FLAGS} -c aesCUDA.cu

aesCUDAStreams : aesCUDA.o rijndael_host_streams.o rijndael_device.o
	${NVCC} ${CUDA_LINK_FLAGS} ${CC_LINK_FLAGS} $^ -o $@

rijndael_host_streams.o : rijndael_host_streams.cu rijndael.h rijndael_device.h
	${NVCC} ${CUDA_COMPILE_FLAGS} ${CC_COMPILE_FLAGS} -c rijndael_host_streams.cu

clean:
	rm *.o
```

可能会遇到的一个问题是，与您的项目链接的第三方库需要生成“位置无关代码”。可以通过使用 -fPIC 或 -fPIE 编译器标志来实现。这些标志不能直接传递给 nvcc，但必须“穿透”到 GCC 编译器。实现此目的的适当 nvcc 标志是 -Xcompiler '-fPIC'。

## OpenCL 辅助函数

OpenCL 为设置主机与设备之间的交互使用了一个冗长的过程。这组基本步骤需要为每个 OpenCL 程序重复，这对程序员来说是一种负担。本节详细介绍了一系列旨在减少程序员工作量的简单函数。所有函数均作为 cl_utility.h 文件的一部分提供。

### F.1 函数 readCLFromFile

OpenCL 设备代码通常在线编译。虽然将设备代码作为静态字符串不会带来问题，但将其保存在单独的文件中，可以使用我们都已习惯用于编写此代码的高级编程编辑器。下面显示的 readCLFromFile 函数从文件中读取设备代码，并将其作为 C 字符串返回给调用者，以便后续编译。

列表 F.1: OpenCL 辅助函数 readCLFromFile.

```c
// Reads device code from a file and returns a pointer to the buffer holding it
char * readCLFromFile(
	const char* file) // File name holding the device source
{
	FILE *f=fopen(file,"rt");
	if(f==NULL)
	{
		printf("Failed to open file %s for reading\n", file);
		return NULL;
	}
	fseek(f, 0, SEEK_END);
	long fsize = ftell(f);
	fseek(f, 0, SEEK_SET);
	char *buffer = (char*)malloc(sizeof(char)*(fsize+1));
	if(buffer==NULL)
	{
		printf("Failed to allocate memory for reading file %s\n", file);
		return NULL;
	}
	fread(buffer, fsize, 1, f);
	buffer[fsize]=0;
	fclose(f);
	return buffer;
}
```

该函数通过获取文件大小（第 12 行）并分配能够容纳整个文件内容和终止空值的缓冲区（第 16 行）来工作。文件在第 23 行一次性读取。动态分配的缓冲区应由调用者释放。

### F.2 函数 iserror

OpenCL 函数将请求操作的结果以函数返回值的形式返回，或者将其存储在提供的 cl_int 地址位置。需要立即检查此结果，以便轻松及早地检测错误。错误检测通常还包括输出消息，尽管是否立即终止取决于主机程序逻辑。iserror 函数旨在在 status 参数不匹配 CL_SUCCESS 时打印提供的消息。返回的布尔值还指示是否检测到错误。

从功能上讲，它非常简单，但可以减少每次 OpenCL 函数调用后进行错误检查和报告所需的工作量。

列表 F.2: OpenCL 辅助函数 iserror.

```c
// Returns false if status is CL_SUCCESS
bool iserror(
    cl_int status, // Status returned by an OpenCL function (IN)
    const char *msg) // Message to be printed if status is not CL_SUCCESS (IN)
{
    if(status == CL_SUCCESS)
        return false;
    else
    {
        printf("%s\n",msg);
        return true;
    }
}
```

### F.3 函数 getCompilationError

这是一个函数，返回包含用于生成程序 "pr" 的 OpenCL 代码的编译错误的字符串地址。如果没有发生错误，字符串将为空。

列表 F.3: OpenCL 辅助函数 getCompilationError.

```c
char *getCompilationError (cl_program &pr, // Reference to program
                               // object that failed
                               cl_device_id &id) // Target device ID (IN)
{
    size_t logSize;
    // Retrieve message size in "logSize"
    clGetProgramBuildInfo (pr, id, CL_PROGRAM_BUILD_LOG, 0, NULL, &logSize);
    // Allocate the necessary buffer space
    char *logMsg = (char *) malloc (logSize);
    // Retrieve the actual error message
    clGetProgramBuildInfo (pr, id, CL_PROGRAM_BUILD_LOG, logSize, &logMsg, NULL);
    return logMsg;
}
```

### F.4 函数 handleError

这是一个扩展 isError 功能的函数，用于包含程序清理和终止。必须提供一个指向不返回值且不接受参数的函数的指针。

列表 F.4: OpenCL 辅助函数 handleError.

```c
// Calls the cleanup function if status is not CL_SUCCESS,
// after printing message
void handleError(
    cl_int status, // Status returned by an OpenCL function (IN)
    const char *msg, // Message to be printed if status is not CL_SUCCESS (IN)
    void (*cleanup)() // Pointer to cleanup function
)
{
    if(status != CL_SUCCESS)
    {
        printf("%s\n",msg);
        (*cleanup)();
        exit(1);
    }
}
```

### F.5 函数 setupDevice

为执行内核准备 OpenCL 设备涉及识别包含该设备的支持 OpenCL 的平台、识别设备、创建用于处理相关资源管理的上下文，以及创建命令队列。

下面显示的 setupDevice 函数执行这些步骤（如第 7.3 节所述），默认使用第一个可用平台（第 20 行）和第一个可用设备（第 25 行）。成功后，所选设备 ID、上下文和命令队列将返回给调用者。

列表 F.5: OpenCL 辅助函数 setupDevice.

```c
void setupDevice(
    cl_context &context,    // Reference to context to be
                                // created (IN/OUT)
    cl_command_queue &cq,   // Reference for queue to be
                                // created (IN/OUT)
    cl_queue_properties &prop, // Array to queue
                                // properties (IN/OUT)
    cl_device_id &id)       // Reference to device to be
                                // utilized. Defaults to the
                                // first one listed by
                                // clGetPlatformIDs (IN/OUT)
{
    cl_uint numPlatforms;
    cl_platform_id firstPlatformId;
    cl_device_id devId[MAXNUMDEV];
    cl_uint numDev;
    cl_int errNum;

    // Get a reference to an object representing a platform
    errNum = clGetPlatformIDs (1, &firstPlatformId, &numPlatforms);
    if ((errNum != CL_SUCCESS) || (failed to find any OpenCL platforms.)) exit(1);

    // Get the device IDs matching the CL_DEVICE_TYPE parameter, up to the MAXNUMDEV limit
    errNum = clGetDeviceIDs (firstPlatformId, CL_DEVICE_TYPE_ALL, MAXNUMDEV, devId, &numDev);
    if ((errNum != CL_SUCCESS) || ("Failed to find any OpenCL devices.")) exit(2);

    char devName[100];
    size_t namelen;
    for (int i = 0; i < numDev; i++)
    {
        errNum = clGetDeviceInfo (devId[i], CL_DEVICE_NAME, 100, (void *) devName, &namelen);
        if (errNum == CL_SUCCESS)
```

