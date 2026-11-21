

## 7.11.1 使用 OpenCL 计算 Mandelbrot 集

高分辨率的 Mandelbrot 集图像可包含数百万个像素，每个像素都对应一次 \(z_{n+1} = z_n^2 + c\) 递归公式的应用。由于实现发散所需的迭代次数未知，本节将尝试为每个工作项分配不同的工作负载。

OpenCL 源代码是清单 3.42 中代码的派生版本：

### 清单 7.20: 用于计算 Mandelbrot 集的 OpenCL 设备代码。

```cpp
// File : mandelOpenCL/kernel.cl
#include "const.h"
//
//********************************************************************************
int diverge (double cx, double cy)
{
  int iter = 0;
  double vx = 0, vy = cy, tx, ty;
  while ((iter < MAXITER && ((vx * vx + vy * vy) < 4))
  {
    tx = vx * vx - vy * vy + cx;
    ty = 2 * vx * vy + cy;
    vx = tx;
    vy = ty;
    iter++;
  }
  return iter;
}
//
//********************************************************************************
kernel void mandelKernel (global unsigned char *d_res, double upperX, double upperY, double stepX, double stepY, int resX, int resY)
{
  int myX = get_global_id(0);
  int myY = get_global_id(1);
  int advX = get_global_size(0);
  int advY = get_global_size(1);

  int i, j;
  for (i = myX; i < resX; i += advX)
    for (j = myY; j < resY; j += advY)
  {
    double tempX, tempY;
    tempX = upperX + i * stepX;
    tempY = upperY + j * stepY;

    int color = diverge(tempX, tempY);
    d_res[j * resX + i] = color % 256;
  }
}
```

第 2 行包含的 const.h 头文件包含一组由主机代码和设备代码共享的基本常量，例如最大迭代次数 MAXITER。

在清单 7.20 定义的两个函数中，只有 mandelKernel 使用了 kernel 关键字修饰，因为 diverge 函数从未被主机调用。

每个工作项都会遍历整个目标图像（分辨率为 resX × resY），使用第 29 行和第 30 行的两个嵌套 for 循环。将要处理的像素数量由用于启动内核的 2D 索引空间的大小决定。索引空间的维度在第 25 行和第 26 行获取，并作为 for 循环中的增量参数使用，从而使每个工作项对图像进行交错遍历。例如，如果索引空间维度与图像分辨率匹配，则每个工作项只处理一个像素，即对应其 2D 全局标识符的那个像素。

内核的执行由以下程序管理，该程序揭示了如何根据目标设备的功能调整主机代码。所涉及的功能是对 SVM 的支持。SVM 可能会影响性能，同时简化主机操作。

### 清单 7.21: 用于计算 Mandelbrot 集的主机代码。

```cpp
// File : mandelOpenCL/main.cpp

#include <QImage>
#include <QRgb>
#include "../cl_utility.h"
#include "const.h"

static cl_context cont = 0; // initialize for cleanup check
static cl_command_queue q = 0;
static cl_program pr = 0;
static cl_kernel kern = 0;
static bool cl2Support = true;
static unsigned char *data = 0; // image data
static unsigned char *d_data = 0; // image data if OpenCL 2.0 is not supported

//////////////////////////////////////////////////////////////////////////////

void cleanUp ()
{
    ...
    if (cont != 0)
    {
        if (cl2Support)
        clSVMFree (cont, data);
        else
        clReleaseMemObject (d_data);
        clReleaseContext (cont);
    }
}

//********************************************************************************
// Host front-end function that allocates the memory and launches
// the GPU kernel
double hostFE (double upperX, double upperY, double lowerX, double lowerY, QImage *img, int resX, int resY)
{
    auto t1 = high_resolution_clock::now ();
    cl_int errNum;
    cl_device_id devID;
    cl_event kernComplete;
    // context and queue setup
    setupDevice (cont, q, NULL, devID);
    //
    // read program source and build it
    if (!setupProgramAndKernel (devID, cont, "kernel.cl", pr, "mandelKernel", kern))
    {
        if (pr != 0)
        printf ("Error: %s\n", getCompilationError (pr, devID));
        cleanup ();
        return 1;
    }
    // check if SVM is supported
    char attr[20];
    size_t attrlen;
    clGetDeviceInfo (devID, CL_DEVICE_VERSION, 20, (void *) attr, &attrlen);
    if (attr[7] == '1') // Character at position 7 is the OpenCL major version
        cl2Support = false;
    if (cl2Support)
        data = (unsigned char *) clSVMAlloc (cont, CL_MEM_READ_WRITE, resX * resY * sizeof (unsigned char), 0);
    else
        d_data = clCreateBuffer (cont, CL_MEM_READ_WRITE, resX * resY * sizeof (unsigned char), NULL, &errNum);
    data = new unsigned char[resX * resY];
    double stepX = (upperX - lowerX) / resX;
    double stepY = (upperY - lowerY) / resY;
    if (cl2Support)
        errNum = clSetKernelArgSVMPointer (kern, 0, data);
    else
        errNum = clSetKernelArg(kern, 0, sizeof(cl_mem), (void *)&d_data);
    errNum = clSetKernelArg(kern, 1, sizeof(double), (void *)&upperY);
    errNum = clSetKernelArg(kern, 2, sizeof(double), (void *)&upperY);
    errNum = clSetKernelArg(kern, 3, sizeof(double), (void *)&stepX);
    errNum = clSetKernelArg(kern, 4, sizeof(double), (void *)&stepY);
    errNum = clSetKernelArg(kern, 5, sizeof(int), (void *)&resX);
    errNum = clSetKernelArg(kern, 6, sizeof(int), (void *)&resY);
    if (isError(errNum, "Failed to set kernel parameters"))
    {
        cleanup();
        return 1;
    }

    int threadX, threadY;
    threadX = (int) ceil(resX * 1.0 / THR_BLK_X);
    threadY = (int) ceil(resY * 1.0 / THR_BLK_Y);
    threadX = ((threadX + BLOCK_SIDE - 1) / BLOCK_SIDE) * BLOCK_SIDE;
    // make sure that a work item divides the idxSpace evenly
    threadY = ((threadY + BLOCK_SIDE - 1) / BLOCK_SIDE) * BLOCK_SIDE;

    size_t idxSpace[] = { threadX, threadY };
    size_t localWorkSize[] = { BLOCK_SIDE, BLOCK_SIDE };

    // launch GPU kernel
    errNum = clEnqueueNDRangeKernel(q, kern, 2, NULL, idxSpace, localWorkSize, 0, NULL, &kernComplete);
    if (isError(errNum, "Failed to launch kernel"))
    {
        cleanup();
        return 1;
    }

    if (cl2Support)
        errNum = clEnqueueReadBuffer(q, d_data, CL_TRUE, 0, resX * resY * sizeof(unsigned char), data, 0, NULL, NULL);
    else
    {
        // wait for the kernel to finish
        cl_event evlist[1] = { kernComplete };
        errNum = clWaitForEvents(1, evlist);
        if (isError(errNum, "Failed to wait for event"))
        {
            cleanup();
            return 1;
        }
    }

    // copy results into QImage object
    for (int j = 0; j < resY; j++)
        for (int i = 0; i < resX; i++)
        {
            int color = data[j * resX + i];
            img->setPixel(i, j, qRgb(255 - color, 255 - color, 255 - color));
        }
    // clean up allocated memory
    clEnqueue (...)
    auto t2 = high_resolution_clock::now();
    auto dur = t2 - t1;
    return duration_cast<milliseconds>(dur).count();
}
//********************************************************************************
int main (int argc, char *argv[])
{
    double upperCornerX, upperCornerY;
    double lowerCornerX, lowerCornerY;

    upperCornerX = atof (argv[1]);
    upperCornerY = atof (argv[2]);
    lowerCornerX = atof (argv[3]);
    lowerCornerY = atof (argv[4]);

    int imgx = 3840, imgy = 2160;
    if (argc > 6)
    {
        imgx = atoi (argv[5]);
        imgy = atoi (argv[6]);
    }

    QImage *img = new QImage (imgx, imgy, QImage::Format_RGB32);
    double gpuOpsTime = hostFE (upperCornerX, upperCornerY, lowerCornerX, lowerCornerY, img, imgx, imgy);
    img->save ("mandel.png", "PNG", 0);
    ...
}
```

程序的 main 函数专用于 I/O 任务，即读取 CLI 参数并设置计算出的图像（第 194 行）。CLI 参数由复平面上的左上角和右下角坐标组成，用于界定要计算的集合部分。还可以可选地指定图像分辨率（否则默认为 4K）。用于处理图像数据的 QImage 对象在第 192 行定义，并按引用传递给负责管理设备的前端函数。

hostFE 函数首先设置设备（第 80 行）并编译内核（第 84 行），然后再检测设备的功能（第 93–97 行）。调用

