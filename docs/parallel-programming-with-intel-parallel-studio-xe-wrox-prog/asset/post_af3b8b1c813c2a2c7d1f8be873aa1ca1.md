
![](img/6cf231bd95f5ddb5207149d4a602ff55_395_0.png)

FIGURE 12-19: The results using the Intel compiler

Amplifier XE has identified that there is still more optimization work that could be explored. Because this chapter is mainly about using Amplifier XE, the optimization effort will not be pursued anymore here. If you want to consider some more optimization techniques, refer to Chapter 4, “Producing Optimized Code.”

## ACTIVITY 12-4: OPTIMIZING THE APPLICATION

In this activity you fix the hardware issue identified in Activity 12-3. In the first two parts, optimization is achieved by modifying the code. In the last part, the optimizations are achieved automatically by using the Intel compiler. You can run this activity on Linux or Windows.

### Implementing Loop Swapping

- 1. Copy the contents of Listing 12-3 into a file named swapped.cpp.
- 2. Swap the three nested loops so that the sequence is as follows:

```
// do the matrix calculation c = a * b
for (i = 0; i < N; i++) {
    for (k=0; k<N; k++) {
        for (j=0; j<N; j++) {
            c[N*i+j] += a[N*i+k] * b[N*k+j];
        }
    }
}
```

- 3. Build swapped.cpp:

### LINUX

```
g++ swapped.cpp -g -O2 -o swapped.exe
```

### WINDOWS

```
cl swapped.cpp /Zi /O2 -o swapped.exe
```

- 4. Make sure the Project Properties page points to swapped.exe.
- 5. Start a new Amplifier analysis and choose General Exploration (following the same instructions as Step 4 of Activity 12-3).
- 6. Start the analysis by pressing the Start button.
- 7. When the analysis is complete, look in the summary window. There should be fields highlighted in pink. (The results may vary, depending on what PC you are running on. You may even find that there are no highlighted fields in your results.)
- 8. Browse to the Bottom-up view and find the biggest hotspot.
- 9. Navigate to the source code by double-clicking the hotspot and confirm that the hardware issues from the summary page are associated with that line.

### Using SSE Instructions to Speed Up the Code

- 10. Copy the contents of Listing 12-3 into a file named sse.cpp.
- 11. Replace the main function with the code in Listing 12-4.
- 12. Build sse.cpp:

### LINUX

```
g++ sse.cpp -msse3 -g -O2 -o sse.exe
```

### WINDOWS

```
cl sse.cpp /Zi /O2 -o sse.exe
```

- 13. Repeat steps 4 to 9, looking at sse.exe.

### Using the Intel compiler

- 14. Rebuild the original matrix.cpp (which you created in step 1 of this activity) with the Intel compiler:

### LINUX

```
icc matrix.cpp -g -O2 -o intel.exe
```

### WINDOWS

```
icl matrix.cpp /Zi /O2 -o intel.exe
```

- 15. Repeat steps 4 to 9, looking at intel.exe.

## USING AMPLIFIER XE'S OTHER TOOLS

Like all good doctors, you will want to use a choice of instruments to help diagnose an unhealthy application. Amplifier XE's bag of instruments includes:

- Predefined analysis types
- Viewpoints
- APIs
- Command-line interface
- Context-sensitive help and Internet-based resources

### Using Predefined Analysis Types

You've already seen how the clock ticks, the number of instructions retired, and the CPI can be gathered from a Lightweight Hotspots analysis. You've also used the General Exploration analysis to spot issues in your code. To do a yet more detailed examination of your program, you can use one of the other predefined analysis types.

A CPU can generate hundreds of different types of events. Using Amplifier XE's predefined analysis types takes the pain out of choosing the right events. Table 12-6 shows the analysis types available.

TABLE 12-6: Predefined Analysis Types for CPU Architecture-level Analysis

| ANALYSIS | DESCRIPTION |
|---|---|
| General Exploration | As the starting point for advanced analysis, identifies and locates the most significant hardware issues that affect performance |
| Memory Access | Identifies where memory access issues affect performance |
| Cycles and uOps | Identifies where micro-operation flow issues affect performance |
| Bandwidth | Identifies where memory bandwidth issues affect performance |
| Bandwidth Breakdown | Identifies where memory bandwidth issues affect performance; transactions are broken down into reads and write backs |
| Front End Investigation | Identifies where front-end issues affect performance |
| Custom designed | Enables you to create your own analysis type based on any of the predefined types |

### Using Viewpoints

Amplifier XE has a number of different viewpoints that represent the results of an analysis. The name of the current viewpoint is displayed in the results tabs, just after the name of the analysis type. Figure 12-20 shows the viewpoint menu, which you can access by clicking on the spanner icon.

![](img/6cf231bd95f5ddb5207149d4a602ff55_398_0.png)

### FIGURE 12-20: Changing the viewpoint

Sometimes it is worth switching between the different viewpoints. For example, while in the General Exploration viewpoint, you might want to see the actual event counts by flipping to the Hardware Event Counts viewpoint. Figure 12-21 shows the summary page of such a viewpoint. In the different viewpoints Amplifier XE uses the existing data but presents it in a different layout. No data is lost or has to be resampled as you swap between viewpoints.

![](img/6cf231bd95f5ddb5207149d4a602ff55_398_1.png)

### FIGURE 12-21: The Hardware Event Counts viewpoint

### Using APIs

Amplifier XE has a number of APIs that you can insert into a program to control an analysis. Table 12-7 lists some of the commonly used APIs when doing an event-based analysis. Some additional user-mode APIs are also available, which have already been described in earlier chapters.

TABLE 12-7: Supported APIs

| PAUSE/RESUME API | DESCRIPTION |
|---|---|
| __itt_pause | Inserts a pause command so that application continues to run but no profiling information is being collected. |
| __itt_resume | Inserts a resume command so that the application continues to run and profiling information is collected. |
| FRAME APIS | |
| __itt_domain_create | Creates a domain to hold frame data. You can create multiple domains to help you separate the data into distinct groupings in the GUI. |
| __itt_frame_begin_v3 | Marks the start of a frame. |
| __itt_frame_end_v3 | Marks the end of a frame. |

> At the time of this writing, some API names were going through a name change. If you have unresolved externals when using the API examples, look in the header file <Amplifier XE install dir>/include/ittnotify.h or check the online documentation.

You can use the Pause and Resume API to turn data collection off and on, respectively, from within the application under test. The Frame API is used to measure the time between two markers, or frames. Use the Frame API when you want to get accurate timing information between two positions in your source code.

### The Pause and Resume API

Listing 12-1 uses the __itt_pause() and __itt_resume() functions to pause and resume the data collection, respectively. The code consists of two functions, LoopOne() and LoopTwo(). The content of these functions is not important; they are added simply to make the example run long enough when profiling. The __ITT_PAUSE and __ITT_RESUME user-defined macros are used to include and exclude the API from the code, depending on whether or not the USE_API macro is defined.

### LISTING 12-1: An example of using the Pause and Resume API

```
#include <stdio.h>
#define USE_API
#ifdef USE_API
#include "ittnotify.h"
#define ITT_PAUSE __itt_pause()
#define ITT_RESUME __itt_resume()
#else
#define ITT_PAUSE
#define ITT_RESUME
#endif
int LoopTwo()
{
    int i;
    for (i = 0; i < 10000000; i++);
    return i;
}
int LoopOne(int i)
{
    i++;
    if (i > 50)
        return i;
    for (int j = 0; j < 10000000; j++);
    return LoopOne(i);
}
int main(int argc, char * argv[])
{
    int a,b;
    ITT_PAUSE; // start paused
    a = LoopOne(0);
    printf("LoopOne Returns %d\n",a);
    ITT_RESUME; // collect data
    b = LoopTwo();
    printf("LoopTwo Returns %d\n",b);
    ITT_PAUSE; // pause data collection
    return a + b;
}
```

If you try to build this code, you must add libittnotify.lib, which you can find in the Amplifier\lib32 or Amplifier\lib64 folders. Use the lib64 version if you are building a 64-bit application; otherwise, use the lib32 version.

You can use the Pause and Resume API to reduce the amount of data you collect. Table 12-8 shows the total size of the data collected with and without the pause/resume.
