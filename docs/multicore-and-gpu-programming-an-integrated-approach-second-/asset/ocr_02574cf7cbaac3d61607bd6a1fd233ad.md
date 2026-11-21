Finally, the greatest distance, as represented by dis[furthest], cannot be output to the console directly. Instead a memory copy from the device to the host must be initiated (line 86) before this action can take place.

# 10.6 Switching device back-ends

Thrust was originally designed to be a CUDA front-end, i.e., the ultimate compilation of the provided algorithms was relegated to a CUDA compiler driver back-end. However, since Thrust version 1.7, we are allowed to use other back-ends for compilation. These so-called device back-ends are:

+   - CUDA compiler driver (default),
+   - OpenMP compiler.
+   - Intel Thread Building Blocks (TBB) templates,
+   - standard C++ compiler.

The choice of device back-end is controlled by the THRUST_DEVICE_SYSTEM symbolic name.4 For example, if one was to compile the histogram program of Section 10.4.2 with the standard C++ compiler, the following line would be required:

```
nvcc histogram.cu -DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_CPP -o histogram_std ->
```

Under certain conditions, it is also possible to switch device back-ends programmatically during runtime, by changing the execution policy. This is discussed in the next section.

The use of the alternative device back-ends may require additional compiler switches, such as library/include file locations, extra libraries to link against, or other compiler directives (these are compiler- and system environment-dependent). Table 10.1 lists the value required for THRUST_DEVICE_SYSTEM and any additional compiler switches for each of the available back-ends. Also, it is advisable to always install the latest Thrust version from the github repository to ensure that the latest bug fixes and features are available.

So, compiling the histogram program for execution using OpenMP or TBB, we would need the commands:

```
#OpenMP
nvcc histogram.cu -DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_OMP -> XCompiler -fopenmp -lgomp -o histogram_omp
#TBB
nvcc histogram.cu -DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_TBB -> ltbb -o histogram_tbb
```