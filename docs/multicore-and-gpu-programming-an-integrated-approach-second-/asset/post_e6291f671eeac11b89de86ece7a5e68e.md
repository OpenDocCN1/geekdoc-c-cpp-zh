
clGetDeviceInfo function with a CL_DEVICE_VERSION parameter returns a string describing the OpenCL version supported by the device. The eighth character in that string is the major version number. Hence, the if statement on line 96 determines if SVM is supported or not. The outcome is saved in the OCL2support global variable declared on line 51, as it is required by various parts of the program, including the cleanup function (see line 61).

If a device is known for supporting OpenCL 2.0 (otherwise CL_DEVICE_SVM_CAPABILITIES is not available), one can query the SVM capabilities by using a different call, similar to the one shown below:

```
cl_device_svm_capabilities svm; // bitfield for supported functionality
clGetDeviceInfo(dev, CL_DEVICE_SVM_CAPABILITIES, sizeof(svm), (void *) &svm, NULL);
SVMsupport = (svm & CL_DEVICE_SVM_FINE_GRAIN_SYSTEM); // checking for required flag
```

Based on the OCL2support flag, either shared or host plus device memory blocks are allocated (lines 99–105) for holding the computed divergence data.

The 2D index space is computed on lines 127–133, based on the size of the block of pixels assigned to each work item and the image dimensions. The per-work-item block is constant, set to THR_BLK_X by THR_BLK_Y. The index space is forcibly made into a multiple of the block size on lines 130 and 131. The alternative (i.e., not being a multiple) is only supported by OpenCL 2.0. The work group is fixed at 16 × 16 = 256 work items, which is a modest choice.

After launching (or rather requesting the launch of) the kernel on line 137, OCL2support is checked to decide whether detecting the end of the kernel's execution will require waiting for the associated event (cl_event object kernComplete on lines 147–157) or it will be implied by the blocking device-to-host data transfer of line 145.

The hostFE function completes after color-coding the results in the OImage object (lines 159–165). It returns the total execution time of the activities involving the device, including setup, compilation, and image postprocessing.

Listing 7.21 employs the Qt library for performing image I/O. Combining the Qt and OpenCL libraries is a matter of a simple one-line addition to the .pro project file, as shown below:

```
# File : mandelOpenCL/oclAndQt.pro
LIBS += -lOpenCL -lpthread
.
```

The OpenCL version has been tested for blocks of 1 × 1, 2 × 2, and 4 × 4 pixels per work item, with the 2 × 2 version yielding a very minor performance advantage,

![](img/3bb2d26f75394d1c5a3c31f11b290faf_687_0.png)

![](img/3bb2d26f75394d1c5a3c31f11b290faf_687_1.png)

**FIGURE 7.11**
Average GPU execution time on an RTX 2060 Super GPU, for different pixel block size assignment per work item, for the Mandelbrot set calculation. The results for the CUDA V1 unified memory version of Section 6.15.1.1 are shown for comparison.

as shown in Fig. 7.11. Since this particular application is also used as a demonstration tool in Chapter 6, we use the same experimental setup as detailed in Section 6.15.1.4 to be able to compare the relative performance of OpenCL versus the best version of CUDA (the “V1 unified” as presented in Section 6.15.1.1).

The CUDA variant outperforms OpenCL on the same hardware for the HD resolution by a very narrow margin, but the ranking is reversed for higher resolutions. Given that the program logic and load distribution per CUDA thread and OpenCL work item are nearly identical, this discrepancy could be possibly attributed to differences in library optimizations concerning data transfers. The software platform used included GCC 9.3 (with identical optimization settings, i.e., -O2), CUDA 11.2, and the 450.102 Nvidia Linux driver. The CUDA times shown here include the data copy to the `OImage` object, as this is part of the OpenCL timings as well.

## 7.11.2 Hybrid calculation of the Mandelbrot set using OpenCL and C++11

In an effort to show how OpenCL can be integrated with C++11 host threads and the benefits that can be harvested, in this section we present a variation of the previous program, where the load is dynamically shared between the host and the device.

The effective partitioning of the target image between the host and the device can be an intricate problem on its own. For this reason we adopt a dynamic load balancing approach akin to the producers-consumers pattern employed in Section 3.12, splitting the image in blocks that are assigned on a first-come, first-served order to the computing threads. One of the host threads is dedicated to the management of the device.

However, because the load that should be assigned to the device has to be of different granularity (i.e., bigger) than the load assigned to the host threads, the size of the block is determined on the spot, based on the type of thread requesting it. So, instead of a buffer holding block specifications that are placed there from a producer thread a priori, we have a monitor class that is publishing an API for getting a “slice” of the target image according to the type of thread making the request.

The partitioning can be performed using geometric decomposition (see Section 2.3.3) in one or two dimensions. 1D groups of columns or rows offer the least complicated approach. In this section we break up the target image in sets of rows of varying height.

The loadMonitor class responsible for this action is shown below:

Listing 7.22: Host code for the combined calculation of the Mandelbrot set by host and device: the load partitioning class.

```
// File : mandelOpenCL_hybrid_Cpp11/main.cpp

#include <atomic>

atomic<int> cpuBlocks(0); // for counting what is assigned to CPU
int gpuBlocks=0;
////////////////////////////////////////////////////////
struct BlockDesc
{
    double upperX, upperY, stepX, stepY;
    int width, height;
    int startCol=0;
    int startRow=0;
};
////////////////////////////////////////////////////////
const int DEVICEALLOC = 64;
const int CPUALLOC = 16;

class LoadMonitor
{
private:
    mutex l;
    int width, height;
    double upperX, upperY; // lowerX, lowerY;
    int currentCol = 0;
    int currentRow = 0;
    double xStep, yStep;
public:
LoadMonitor (double ux, double uy, double lx, double ly, int w,
int h):upperX (ux), upperY (uy), width (w), height (h)
{
xStep = (lx - upperX) / width;
yStep = (upperY - ly) / height;
}
bool getNextBlock (BlockDesc & d, bool isDevice = false);
};
// returns true if the d structure is populated. False if work is
// done
bool LoadMonitor::getNextBlock (BlockDesc & d, bool isDevice)
{
lock_guard<mutex> lg(l);
if (currentRow == height)
return false;
// row-wise partitioning
d.upperY = upperY - yStep * currentRow;
d.upperX = upperX ;
d.stepX = xStep;
d.stepY = yStep;
d.height = 1;
d.startRow = currentRow;
if (isDevice)
{
if (height - currentRow < DEVICEALLOC)
return false;
currentRow += DEVICEALLOC;
d.height = DEVICEALLOC;
}
else
{
int toAlloc = (height - currentRow >= CPUALLOC) ? CPUALLOC :
height - currentRow;
currentRow += toAlloc;
d.height = toAlloc;
}
return true;
}
...
```

Each thread calls the getNextBlock method (definition starts at line 38) of a shared LoadMonitor instance, which is initialized with the image dimensions and the opposite corners’ (upper-left and lower-right) coordinates in the complex plane (constructor on lines 29–33).

The code is instrumented so that the load collectively assigned to the CPU cores or the GPU can be reported at the end. The counter variables defined on lines 5 and 6 are used towards this goal. Finding how the load shifts to the CPU or the GPU based on the load characteristics, i.e., which device will dominate in load consumption, is left as an exercise.

The type of device (CPU or GPU) controlled by the calling thread is passed as a parameter to the getNextBlock method, allowing the monitor to assign DEVICEALLOC rows at a time to the GPU or CPUALLOC (or less if not enough remain, as per line 61) rows at a time to a CPU thread. The monitor fills in an instance of the BlockDesc structure (defined on lines 8–14) as supplied by the calling thread to indicate the part of the target image assigned.

The values of the DEVICEALLOC and CPUALLOC symbolic constants are just educated guesses.

Finally, getNextBlock returns false if all the image parts have been assigned, prompting the termination of the calling thread.

The remaining modifications covering the OpenCL program in Listing 7.21 are shown below:

### Listing 7.23: Host code for the combined calculation of the Mandelbrot set by host and device: the C++ threads and the OpenCL front-end.

```
70 // File : mandelOpenCL_hybrid_Cpp11/main.cpp
71 //**************************************************************
72 int divergence(double cx, double cy) {
73 ...
74 }
75 }
76 void hostThread (shared_ptr <OImage > img, shared_ptr < LoadMonitor >
77 > mon) {
78 {
79 BlockDesc work;
80 while (mon->getNextBlock (work)) {
81 cpuBlocks.fetch_add(1);
82 for (int i = 0; i < work.width; i++) {
83 for (int j = 0; j < work.height; j++) {
84 double temp_x, temp_y;
85 temp_x = work.upperX + i * work.stepX;
86 temp_y = work.upperY - j * work.stepY;
87 int color = diverge(temp_x, temp_y);
88 img->setPixel(work.startCol + i, work.startRow + j, qRgb(
89 (256 - color, 256 - color, 256 - color));
90 }
91 }
```
