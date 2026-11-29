
```cpp
void Profiler::handleEvent(cl::Event event) {
#ifndef DISABLEPROFILING
    void *objpointer = this;
    clRetainEvent(event()); // this is needed to work on broken implementations.
    event.setCallback(CL_COMPLETE, (void (CL_CALLBACK *)(cl_event, cl_int, void *))
    Profiler::callbackFunction, objpointer);
#endif
}
```

Listing 3.44: The method that sets up the callback function.

```cpp
void Profiler::callbackFunction(cl_event event,
cl_int event_command_exec_status,
void *user_data) {
if (event.command_exec_status == CL_COMPLETE) {
Profiler *p = (Profiler*)user_data;
while (p->lock == 0) usleep(1);
p->lock = 1;
p->profilerItems.push_back(ProfilerItem(event));
p->lock = 0;
clReleaseEvent(event);
}
}
```

Listing 3.45: The callback function that handles the event finish.

The usage of the functions clRetainEvent and clReleaseEvent is because it prevents broken implementations from releasing a cl_event object before execution of a callback function. The function clRetainEvent increases the references number of the cl_event object so it will not be released too early. Then the function clReleaseEvent decreases the reference count. If the reference count of this object is zero, then the OpenCL implementation releases the resources occupied by this object.

```cpp
cl_int clRetainEvent ( cl_event event );
Increments the event reference count.
```

```cpp
cl_int clReleaseEvent ( cl_event event );
Decrements the event reference count.
```

The constructor used in the function from listing 3.45 is presented in listing 3.46. This constructor obtains profiling information and stores it into the ProfilerItem object fields.

```cpp
1 ProfilerItem::ProfilerItem(cl_event event) {
2 clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_QUEUED,
3 sizeof(cl_ulong), &times[0], NULL);
4 clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_SUBMIT,
5 sizeof(cl_ulong), &times[1], NULL);
6 clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_START,
7 sizeof(cl_ulong), &times[2], NULL);
8 clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_END,
9 sizeof(cl_ulong), &times[3], NULL);
10 }
```

Listing 3.46: The constructor of ProfilerItem class.

```cpp
1 MatrixOCL & MatrixOCL::operator=(const MatrixOCL &orig) {
2 if (this != &orig) {
3 setSize(orig.h, orig.w);
4 queue.enqueueCopyBuffer(queue, orig.data_dev, data_dev, 0, 0, h * w *
5 sizeof(cl_float), NULL, &event);
6 profilers[copy_prof].handleEvent(event);
7 }
8 return *this;
9 }
```

Listing 3.47: The overloaded '=' operator for MatrixOCL that is in CGM example.

The CGM example is in the attached disk, so the whole source code will not be presented here. However, some basic information about this application is needed in order to explain the profiling method used in it. The CGM program uses a simple matrix class for calculation. There are two implementations of the matrix – MatrixOCL that implements basic matrix operations on host CPU, and MatrixOCL, which implements exactly the same functionalities but operates using OpenCL. The example is in fact a small benchmark that runs both implementations and displays the execution times. The MatrixOCL, however, contains a more sophisticated method of calculating execution times – the profiling functionalities included in OpenCL API.

In the OpenCL implementation in the CGM example, there are multiple Profiler objects, one for each kernel. This construction allows for calculation of the execution times of every kernel. There are also some for memory operations like read, write and copy.

The usage of the Profiler object can be seen in listing 3.47. This is the implementation of an overloaded '=' operator. It copies content of one MatrixOCL object into another. It uses a buffer copy operation to transfer data between matrices. Note that the method cl::CommandQueue::enqueueCopyBuffer generates a cl::Event object. This is the object that represents this copy operation. Then the selected profiler is ordered to set the event callback using the method shown in listing 3.44. The array profilers is defined in 3.48. The constant value copy_prof stores an index on this array. This is for convenience.

```cpp
Profiler MatrixOCL::profilers [MatrixOCL::PROFILER_COUNT];
```

Listing 3.48: Declaration of array of Profiler objects.

```cpp
void MatrixOCL::profilersPrint() {
queue.finish();
double summaryTime = 0;
for (int i = 0; i < PROFILER_COUNT; i++) {
    profilers[i].print();
    std::cout << "Summary Time [" << i << "] : " << profilers[i].getSummaryTime() << std::endl;
    summaryTime += profilers[i].getSummaryTime();
}
std::cout << "prof: SUMMARY_TIME: " << summaryTime << std::endl;
}
```

Listing 3.49: The method that prints the summary profiling report.

The usage of an array instead of separate Profiler objects is that it is possible to automatically display a summary report and operate on the whole collection of these objects at once. The method that does this is shown in listing 3.49. It just iterates through every Profiler object and shows the summary computation time.

## The Results Explained

This CGM example was executed on a CPU and a GPU to compare how the kernel execution times differ. The exact specification of the hardware is not very important, because the results will be similar for these classes of hardware. The results for the Phenom II CPU can be seen in listing 3.51 and for the GeForce GTS 250 GPU in listing 3.50. This is the same application, but run on different hardware. The results are shown in seconds. The results from the profiler are on the lines starting with the word "prof:".

```cpp
Time : 44.9375
prof: matrix_mul: 40.7348
prof: matrix_scalar_mul: 0.0286804
prof: matrix_add: 0
prof: matrix_sub: 0.0198583
prof: matrix_transpose: 0.074825
prof: matrix_negate: 0
prof: matrix_transpose: 0.0420781
prof: normal_square: 0.0559362
prof: scalar_div: 0.037704
prof: write: 5.792e-06
prof: read: 0
prof: copy: 2.24947
prof: SUMMARY_TIME: 43.2433
```

Listing 3.50: The computation times for the CGM experiment run on GPU.

```cpp
Time : 45.9646
prof: matrix_mul: 15.6315
prof: matrix_scalar_mul: 0.110661
prof: matrix_add: 0
prof: matrix_sub: 0.111795
prof: saxpy_kernel: 0.274134
prof: matrix_negate: 0
prof: matrix_transpose: 0.220076
prof: normal_square: 2.31258
prof: scalar_div: 0.0038257
prof: matrix_dot: 0
prof: read: 0
prof: copy: 26.3449
prof: SUMMARY_TIME: 45.0095
```

Listing 3.51: The computation times for the CGM experiment run on CPU.

In the example configuration where the GPU was used, the kernel that executed most of the time was `matrix_mul`, the kernel that performs matrix multiplication. This would be the point to start with optimization. However if the application was executed on the CPU device, the typically operation took less time than the copy operation. This is because GPUs usually contain more efficient memory bus than CPU.

Note that the time measured by the system timer differs from the one returned from OpenCL profiling functions. This is because OpenCL registers only the time of execution of different OpenCL kernels and memory operations, but not the time that is consumed by the host code that enqueues these operations. It is also impossible to measure the time of allocation and release of OpenCL memory objects by directly using profiling methods.

To sum up: The profiler included in OpenCL can provide valuable information about the execution of an application. This information can then be used to locate the kernels that need to be optimized. In the example, the kernel that really needs some optimization is the operation of matrix multiplication. In fact, this kernel was executed for the matrix × vector because of the CGM algorithm construction. In a real-life case, the next step would be to modify the multiplication algorithm. This is shown in section 3.3.6.

Note that, depending on the hardware and drivers, it is possible that the summary execution time calculated as the sum of execution times obtained from profiling functions can be higher than the time measured by the host, as the difference between computation start and finish with synchronization at the beginning and the end. This is because a properly written OpenCL application uses the OpenCL `finish` command very rarely, so the OpenCL implementation can determine which parts of the computation can be done in parallel and then execute it in this way to utilize the maximum of resources. In this case, the host time will tell how long the execution lasts. The time from the profiler will tell how long the calculation would take if consecutive kernel executions and memory transfers were executed sequentially.
