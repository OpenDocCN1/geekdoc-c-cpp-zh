
MPI errors are by default fatal. The MEC macro can only be useful if the default behavior is changed to MPI_ERRORS_RETURN as explained in Section 5.10.

There is a number of profiling and tracing tools available for high-performance computing (HPC), which also encompasses MPI. Profiling refers to getting how much time is consumed by different parts of the program, while tracing refers to getting when events take place during the execution. Profiling can help us determine where most time is spent, while tracing allows us to pinpoint where load imbalances occur or communication delays take place.

Profiling and tracing offer complementary viewpoints on the performance of a software system, and although very similar techniques are used to perform them, their requirements are quite different. Tracing in general is a much more expensive technique in terms of time and system resource consumption.

The following is a list of some of the most prominent open source profiling and tracing tools today:

- Scalasca is a joint project of several German academic institutions, hosted by the Technical University of Darmstadt (https://www.scalasca.org/). Scalasca uses the Score-P system for instrumenting code. Score-P also allows manual code instrumentation, i.e., the programmer can flag the region or regions of interest, making the analysis reports more intuitive. Scalasca offers a GUI front-end for examining the analysis reports. Scalasca's main feature is that it automatically detects inefficiencies in communication patterns. Scalasca through Score-P also offers analyses of MPI, CUDA, OpenMP, OpenCL, and OpenACC programs.

- Tuning and Analysis Utilities (TAU), by the University of Oregon (http://tau.uoregon.edu/), is a highly portable profiling and tracing toolkit that runs on most HPC platforms. It is a mature set of tools (development started in 1997) that can analyze programs in C/C++, Fortran, Python, and Java. TAU uses the Program Database Toolkit (PDT) to instrument (i.e., annotate with timing code) programs that employ MPI, CUDA, OpenMP, and OpenCL, providing a comprehensive solution to code analysis. TAU can also perform instrumentation without recompiling the code by library preloading. This way though, only the calls to the selected libraries can be traced.

Both TAU and Scalasca are offered under a BSD-style license. In the following sections we provide a brief introduction to both toolkits, as they complement each other nicely. TAU on the one hand can provide detailed execution tracing, while Scalasca focuses on communication pattern analysis, partially automating the detection of problem areas. Both are quite sophisticated tools that can be customized/configured to perform in different ways.

### 5.2.1.1 Brief introduction to Scalasca

Scalasca has a lengthy but straightforward installation process, as the software consists of several modules that have to be installed separately in sequence. In this section we are not considering the installation specifics.

Scalasca operates in three phases:

- 1. "Skin" phase: preparing the code for measurements. This is done by using the scorep command or scalasca -instrument.
- 2. "Scan" phase: running the application under the control of Scalasca and collecting the measurements, using the scan or scalasca -analyze commands.
- 3. "Square" phase: interactively exploring the measurements analysis report, using the square or scalasca -examine commands.

In the "skin" phase, the code is compiled under the control of Score-P, so that measurement code is inserted at places of interest (e.g., surrounding MPI calls). This means that a compilation command such as:

```
$ mpic++ -O2 foo.cpp -o foo
```

would need to change to any of the following:

```
$ scalasca -instrument mpic++ -O2 foo.cpp -o foo
# OR
$ scorep mpic++ -O2 foo.cpp -o foo
# OR
$ scorep-mpicxx -O2 foo.cpp -o foo
```

The change in the executable's size reflects the added instrumentation code.

In case a QMake project is used to build the program, the only change required is to the symbolic names identifying the compiler and linker:

```
QMAKE_CXX = scorep mpic++
QMAKE_CC = scorep mpicc
QMAKE_LINK = scorep mpic++
```

During phase 2, execution also needs to be performed under the control of Scalasca. For sequential or OpenMP programs this means:

```
$ scalasca -analyze ./foo foo_parms
# OR
$ scan ./foo foo_parms
```

For MPI programs, the mpirun launcher needs to be involved as well:

```
$ scan mpirun -np 4 ./foo foo_parms
```

The execution results in the creation of a so-called experiments archive folder (inside the working directory) for holding the measurement files. The folder name reflects to a degree the experiment setting (e.g., includes the name of the executable and the number of MPI nodes), and it cannot be overwritten by another experiment. Keeping the experiment results in separate repositories allows comparisons between runs.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_353_0.png)

FIGURE 5.23
A screenshot of the CubeGUI results browser. The trace displayed corresponds to a run of the Mandelbrot fractal generating program explained in Section 5.25.1.

By default, Scalasca performs only profiling. If tracing is required, the `-t` switch must be used during the program launch, e.g.:

```
$ scan -t mpirun -np 4 ./foo_foo_params
```

Finally, the collected results can be analyzed and inspected by calling:

```
$ scalasca -examine scorep_foo_4xp_trace
# OR
$ square scorep_foo_4xp_trace
```

The only parameter required is the name of the experiments archive folder. This launches a GUI similar to the one shown in Fig. 5.23.

The results are displayed in three panes that are coupled/connected. Each pane shows a tree view of the results (with internal tree nodes showing the overall/cumulative value of their content (e.g., execution time) and the leaf nodes showing their exclusive values. The left pane shows a list of performance metrics, color-coded according to their severity. These include execution time, MPI calls, critical path analysis, etc. Once one of these metrics is selected, the middle pane displays a call tree, with each call again color-coded with its contribution to the corresponding metric. Upon selecting one of these calls, the program displays on the right pane how the call performed on each of the processes used in the run. The right pane can display alternative views of the data, such as statistical plots.

Score-P also provides the means for a programmer to define regions of code that need to be instrumented by using the following pairs of preprocessor macros:

- SCOREP_USER_FUNC_BEGIN() and SCOREP_USER_FUNC_END() for functions.
- SCOREP_USER_REGION_BEGIN() and SCOREP_USER_REGION_END() for arbitrary blocks of code.

These must be provided in matching pairs, but they can also be nested. In the first case, measurements are associated with the function name. In the second case, an identifier must be defined before the beginning of the region, so that it can be associated with the corresponding measurements, using the SCOREP_USER_REGION_DEFINE() macro. This identifier becomes a region’s “handle”.

The SCOREP_USER_REGION_BEGIN() macro takes three parameters:

```
SCOREP_USER_REGION_BEGIN(handle, // as defined by
// SCOREP_USER_REGION_DEFINE
name, // a unique string naming the region
type) // symbolic constant declaring the
// region’s type, or a bitwise OR
// combination of them. Options:
// SCOREP_USER_REGION_TYPE_COMMON,
// SCOREP_USER_REGION_TYPE_FUNCTION,
// SCOREP_USER_REGION_TYPE_LOOP,
// SCOREP_USER_REGION_TYPE_DYNAMIC,
// SCOREP_USER_REGION_TYPE_PHASE
```

The SCOREP_USER_REGION_END() needs only the region’s handle passed as a parameter to properly match the opening macro.

For example, to examine the matrix multiplication performance in Listing 5.20, we would have to do the following modifications:

Listing 5.30: Modifications to the matrix multiplication example of Listing 5.20 in order for Scalasca to instrument the MPartial function loops.

```
1 // File : matrix-Multiscalasca-cpp
2
3 #include <SCOREP_User.h>
4
5 void MPartial (unique_ptr<double[]> & a, unique_ptr<double[]> & b,
6 unique_ptr<double[]> & c, int rowsA, int colsA, int colsB, int
7 trueBools)
8 {
9 SCOREP_USER_REGION_DEFINE(test_r); // test_r does not need to be
10 defined
11
12 SCOREP_USER_REGION_BEGIN(test_r, "mm", SCOREP_USER_REGION_TYPE_LOOP); // labeled with "mm"
13 for (int i = 0; i < rowsA; i++)
14 for (int j = 0; j < colsB; j++)
15 {
16 double temp = 0;
17 for (int n = 0; n < colsA; n++)
18 temp += A[i * colsA + n] * B[n * trueBools + j];
19
20 C[i * trueBools + j] = temp;
```
