statistics, it is desirable, especially in the case of multi-threaded host programs that use different contexts/streams, to have a single CPU thread generate all the GPU operations in the same sequence every time.

The above problems can be minimized or eliminated by performing focused instead of whole-program profiling. In **focused profiling** only parts of the program which are executed between calls to the `cudaProfilerStart()` and `cudaProfilerStop()` functions will be profiled, i.e., the profiling is controlled programmatically from within the profiled program. The skeleton of a focused profiled program would be similar to:

```
#include <cuda_profiler_api.h> /* necessary include file */
...
cudaProfilerStart();
...
// calls to CPU and GPU routines
...
cudaProfilerStop();
...
```

The Visual Profiler when run as a stand-alone program can also perform **guided analysis**, i.e., it can run an analysis phase where a set of problem areas are identified in the program, and solutions are proposed. An example of the results of the guided analysis is shown in Fig. 6.31. A detailed example of how a profiler can be used to guide our design decisions is provided in Section 6.15.

This facility is not available for compute capability 7.5 and above devices, as it has been delegated to Nsight Compute. Nsight Compute can be executed in a variety of configurations, including in the form of a client-server setup, where the CLI profiles an application under the control of the GUI interface for interactive profiling sessions. Upon launching `nv-nsight-cu`, a user can use the “Quick Launch” shortcut to specify the profiler execution settings (see Fig. 6.32).

Upon running the profiler, the results are stored in an `.nsight-cuprof-report` file that can be opened separately by the GUI front-end. The profiler can also be executed by copying-and-pasting the “Command Line” textbox contents (see Fig. 6.32(2)) in a console window, which allows for more flexibility, e.g., running the profiler remotely or using special permissions (superuser).

Nsight Systems mirrors the design philosophy of Nsight Compute, providing a CLI utility (`nsys`) and a GUI front-end (`nsight-sys`), but at the moment of this writing the GUI component is a bit spartan. Fortunately, one can use `nsys` to do the profiling and `nsight-sys` for inspecting the outcome.

In order to use focused profiling with `nsys`, the “-c cudaProfilerApi” switch needs to be employed. For example: