

```cpp
fr[i] = make_shared<MandelFrame>(ux, uY, lX, lY, resolutionX, resolutionY, frame, iter);
work0.append( make_unique<MandelRegion>(ux, uY, lX, lY, 0, 0, resolutionX, resolutionY, fr[i]));
ux += sx1;
uY += sy1;
lX += sx2;
lY += sy2;
iter += iterInc;
}
// generate the threads that will process the workload
unique_ptr<thread> thr[numThreads];
for (int i = 1; i < numThreads; i++)
    thr[i] = make_unique<thread>( move(CalcThr(&work0, false) ));
// use the main thread to run one of the workers
if (enableGPU)
{
    CUDAmemSetup(resolutionX, resolutionY);
    CalcThr(&work0, true)();
    CUDAmemCleanup();
}
else
    CalcThr(&work0, false)();
for (int i = 1; i < numThreads; i++)
    thr[i]->join();
return 0;
}
```

主程序从命令行和关联文件中读取输入参数（第 103–128 行），生成与需要计算的帧对应的 MandelFrame 实例（第 137–162 行），并生成将处理工作负载的工作线程（第 165–167 行）。

设置完成后，主线程将充当工作线程（在计算期间没有理由让其空闲），方法是创建并调用一个 CalcThr 仿函数的实例（第 170–177 行）。如果启用了 GPU 计算，主线程在调用仿函数之前分配所需的设备内存（第 172 行）。

如前所述，每个线程从工作队列中提取一个 MandelRegion 对象（第 77 行），并通过调用 MandelRegion::examine() 方法（如清单 11.8 的第 232–297 行所示）来评估接下来应该做什么。尽管该方法的大小和语句长度可能看起来令人生畏，但实际逻辑非常简单：第 237–260 行计算（如果在评估“父”区域期间之前未完成）区域四个角发散（或不发散）所需的迭代次数，并在第 263 行评估由 Eq. (11.42) 描述的条件。

如果满足条件，则通过调用 `MandelRegion::compute()` 方法计算区域的像素。否则，区域将被分割为四个大小相等的子区域（第 269–296 行），并追加到工作队列中。父区域四个角的信息通过第 282、285、288 和 291 行保留在新的 `MandelRegion` 实例中。

`MandelRegion::compute()` 方法（第 186–228 行）根据线程提供的参数（`onGPU`）在 GPU（第 194–212 行）或 CPU（第 214–227 行）上执行计算。

## 清单 11.8：`MandelRegion` 类的核心部分，负责执行计算。

```cpp
// File : mandelbrot_hybrid/mandelregion.cpp
...
void MandelRegion::compute (bool onGPU)
{
    double stepX = ownerframe->stepX;
    double stepY = ownerframe->stepY;
    QImage *img = ownerframe->img;
    int MAXRAY = ownerframe->MAXITER;

    if (onGPU)
    {
        unsigned int *h_res;
        int pitch;

        hostFE (upperX, upperY, lowerX, lowerY, pixelsX, pixelsY, &
            h_res, &pitch, MAXRAY);

        pitch /= sizeof (int);

        // copy results into QImage object
        for (int i = 0; i < pixelsX; i++)
            for (int j = 0; j < pixelsY; j++)
            {
                int color = h_res[i * pitch + j];
                if (color == MAXRAY)
                    img->setPixel (imageX + i, imageY + j, qRgb (0, 0, 0));
                else
                    img->setPixel (imageX + i, imageY + j, colormap[color]);
            }
    }
    else // CPU execution
    {
        for (int i = 0; i < pixelsX; i++)
            for (int j = 0; j < pixelsY; j++)
            {
                double tempx, tempy;
                tempx = upperX + i * stepX;
                tempy = upperY - j * stepY;
            }
    }
}

int color = diverge (tempx, tempy);
if (color == MAXRAY)
    img->setPixel (imageX + i, imageY + j, qRgb (0, 0, 0));
else
    img->setPixel (imageX + i, imageY + j, colormap[color]);
}
}

//
// if the region is small enough, process it, or split it in 4
// regions
void MandelRegion::examine (WorkQueue & q, bool onGPU = false)
{
    int miniter = INT_MAX, maxiter = 0;
    // evaluate the corners first
    for (int i = 0; i < 4; i++)
    {
        if (cornersiter[i] == UNKNOWN)
        {
            switch (i)
            {
                case (UPPER_RIGHT):
                    cornersiter[i] = diverge (lowerX, upperY);
                    break;
                case (UPPER_LEFT):
                    cornersiter[i] = diverge (upperX, upperY);
                    break;
                case (LOWER_RIGHT):
                    cornersiter[i] = diverge (lowerX, lowerY);
                    break;
                default: // LOWER_LEFT
                    cornersiter[i] = diverge (upperX, lowerY);
            }
        }
        if (miniter > cornersiter[i])
            miniter = cornersiter[i];
        else if (maxiter < cornersiter[i])
            maxiter = cornersiter[i];
    }
    // either compute the pixels or break the region in 4 pieces
    if (maxiter - miniter < diffThresh * maxiter || pixelsX * pixelsY < pixelSizeThresh)
    {
        compute (onGPU);
        ownerframe->regionComplete ();
    }
    else
    {
        double midDiagX1, midDiagY1; // data for determining the
        // new subregions
        double midDiagX2, midDiagY2;
        int subImageX, subImageY;
        subImageX = pixelsX / 2; // concern the upper left quad.
        subImageY = pixelsY / 2;
        midDiagX1 = upperX + (subImageX - 1) * ownerframe->stepX;
        midDiagY1 = upperY - (subImageY - 1) * ownerframe->stepY;
        midDiagX2 = midDiagX1 + ownerframe->stepX;
        midDiagY2 = midDiagY1 - ownerframe->stepY;

        unique_ptr<MandelRegion> sub[4];
        sub[UPPER_LEFT] = make_unique<MandelRegion>(upperX, upperY,
            midDiagX1, midDiagY1, imageX, imageY, subImageX, subImageY,
            ownerframe);
        sub[UPPER_LEFT]->cornersiter[UPPER_LEFT] = cornersiter[UPPER_LEFT];
        sub[UPPER_RIGHT] = make_unique<MandelRegion> (midDiagX2,
            upperY, lowerX, midDiagY1, imageX + subImageX, imageY,
            pixelsX - subImageX, subImageY, ownerframe);
        sub[UPPER_RIGHT]->cornersiter[UPPER_RIGHT] = cornersiter[UPPER_RIGHT];
        sub[LOWER_LEFT] = make_unique<MandelRegion>(upperX, midDiagY2,
            midDiagX1, lowerY, imageX, imageY + subImageY, subImageX,
            pixelsY - subImageY, ownerframe);
        sub[LOWER_LEFT]->cornersiter[LOWER_LEFT] = cornersiter[LOWER_LEFT];
        sub[LOWER_RIGHT] = make_unique<MandelRegion> (midDiagX2,
            midDiagY2, lowerX, lowerY, imageX + subImageX, imageY +
            subImageY, pixelsX - subImageX, pixelsY - subImageY,
            ownerframe);
        sub[LOWER_RIGHT]->cornersiter[LOWER_RIGHT] = cornersiter[LOWER_RIGHT];

        for (int i = 0; i < 4; i++)
            q.append(move(sub[i]));
        ownerframe->regionSplit ();
    }
}
...
```

CPU 代码是一个简单的嵌套循环，按顺序遍历区域的所有可能像素。GPU 代码由清单 11.9 中所示的 hostFE() 函数管理，与清单 6.45 所示的代码几乎相同。两个程序之间最显著的区别在于设备内存管理：而在清单 6.45 中，一次性内核启动只需要一次分配和释放，在本节中，则需要执行多次内核调用。在这种情况下，多次分配/释放将严重影响性能。出于此原因，可能需要的最大全局设备内存量会预先分配（函数 CUDAmemSetup()，第 349–354 行）。根据 hostFE() 将处理的区域宽度（resx），内存步距（pitch）会即时计算（第 366–368 行），以保持内存访问合并。

## 清单 11.9：用于执行 GPU 计算的内核和前端函数。

```cpp
// File : mandelbrot_hybrid/kernel.cu

static const int BLOCK_SIDE = 16; // size of 2D block of threads

////////////////////////////////////////////////////////////////////////////
__device__ int diverge (double cx, double cy, int MAXITER)
{
    int iter = 0;
    double vx = cx, vy = cy, tx, ty;
    while (iter < MAXITER && (vx * vx + vy * vy) < 4)
    {
        tx = vx * vx - vy * vy + cx;
        ty = 2 * vx * vy + cy;
        vx = tx;
        vy = ty;
        iter++;
    }
    return iter;
}

////////////////////////////////////////////////////////////////////////////
__global__ void mandelKernel (unsigned char *d_res, double upperX, double upperY, double stepX, double stepY, int resx, int resy, int pitch, int MAXITER)
{
    int myx, myy;
    myx = blockIdx.x * blockDim.x + threadIdx.x;
    myy = blockIdx.y * blockDim.y + threadIdx.y;
    if (myx >= resx || myy >= resy)
        return;

    double tempX, tempY;
    tempX = upperX + myx * stepX;
    tempY = upperY - myy * stepY;
    int color = diverge (tempX, tempY, MAXITER);
    d_res[myy * pitch/sizeof(int) + myx] = color;
}

////////////////////////////////////////////////////////////////////////////
int maxResX = 0;
int maxResY = 0;
```

