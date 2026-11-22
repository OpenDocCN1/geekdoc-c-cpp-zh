
```
LISTING 12-1: An example of using the Pause and Resume API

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
int LoopTwo() { int i; for (i = 0; i < 10000000; i++); return i; }
int LoopOne(int i)
{
    i++;
    if ( i > 50)
        return i;
    for (int j = 0 ; j < 10000000; j++);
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

| METHOD | DATA SIZE |
|---|---|
| No pauses | 92.2k |
| With pauses/resumes | 42.0k |

## The Frame API

Frame rate analysis was added to Amplifier XE to help game programmers analyze how many frames or pictures are being displayed per second. Although developed with game programmers in mind, the Frame API can be applied to any piece of code. Listing 12-2 shows a loop that iterates 100,000 times — this is the frame in this example. Within the loop, two delays are inserted to simulate frames with different amounts of time.

![](img/95510668a15e5b51abb9eb70491c7c24_401_0.png)

```
#include <ittnotify.h>

int main()
{
    __itt_domain* pd = __itt_domain_create( "Time" );
    pd->flags = 1; // enable domain

    for(int i = 0; i < 100000; i++)
    {
        // mark the beginning of the frame
        __itt_frame_begin_v3( pd,NULL);

        // simulate frames with different timings
        if(i%3)
        for(int j = 0; j < 30000; j++); // a delay
        else
        for(int j = 0; j < 11200; j++); // another delay

        // mark the end of the frame
        __itt_frame_end_v3( pd,NULL);
    }
    return 0;
}
```

On Windows the program can be built using the following command:

```
cl /Od /Zi main.cpp -I"%VTUNE_AMPLIFIER_XE_2011_DIR%\include"
"%VTUNE_AMPLIFIER_XE_2011_DIR%\lib64\libittnotify.lib"
```

Figure 12-22 shows a zoomed-in view of the analysis. In the timeline view there is an extra bar that displays the frame rate. At the top of the timeline, each frame is marked with a blue line. The Bottom-up pane is organized by Frame Domain/Frame Type/Frame Function. Notice that Amplifier XE splits the frames into fast and slow frames.

![](img/95510668a15e5b51abb9eb70491c7c24_402_0.png)

FIGURE 12-22: An example frame analysis

> Chapter 15, “Parallel Track Fitting in the CERN Collider,” includes another example of using the Frame API.

## Using Amplifier XE from the Command Line

You can use the command-line interface (CLI) to Amplifier to collect, compare, and view profiling data. The tool uses the same data collector as the GUI version, so the data collected has the same level of detail as the profiling were launched from the GUI. The CLI was designed so that Amplifier could be used in scripted and automated test environments.

You can generate a command line from an existing project by clicking the Get Command Line button in the Analysis Type window (see Figure 12-23).

![](img/95510668a15e5b51abb9eb70491c7c24_403_0.png)

FIGURE 12-23: An Analysis Type window with the Get Command Line button

Here's the command-line syntax:

```
ampl-cl <-action-option> [modifier-options] [--] <target> [target-options]
```

- <action-option> is the action Amplifier XE performs — for example, collecting data or generating a performance report.
- [modifier-options] are various command-line options defining the action.
- <target> is the application to analyze.
- [target options] are the options of the analyzed application.

So, for example:

```
$ ampl-cl -collect hotspots -r r001hs -- C:\test\example.exe
```

- -collect is an action.
- hotspots is an argument of the action option.
- -r is a modifier option.
- r001hs is an argument of modifier option.
- C:\test\example.exe is the target.
- If you have correctly installed Parallel Studio XE, the command ampl-xe should be available from the Parallel Studio XE command prompt (Windows) and the command shell (Linux).

## Finding More Information

Here are some resources that you might find helpful:

- The online help that comes with Amplifier XE
- Intel 64 and IA-32 Architectures Software Developers Manuals (www.intel.com/products/processor/manuals)
- The Software Optimization Cookbook, Second Edition: High-Performance Recipes for IA-32 Platforms, by Richard Gerber et al. (www.intel.com/intelpress)
- VTune Performance Analyzer Essentials: Measuring and Tuning Techniques for Software Developers, by James Reinders (www.intel.com/intelpress)
- User forums, such as at http://software.intel.com/en-us/forums/intel-vtune-performance-analyzer

## THE EXAMPLE APPLICATION

## LISTING 12-3: matrix.cpp

```
//Naive matrix multiply
//Warning, this implementation is SLOW!
#include <stdio.h>
#include <time.h>
#include <stdlib.h>

#define DEFAULT_SIZE 1000

// pointers for matrices
double *a, *b, *c;
int N; // stores width of matrix(if N = 2, then matrix will be 2 * 2)

// function prototypes
void init_arr(double a[]);
void print_arr(char* name, double array[]);
void zero_arr(double a[]);
int main(int argc, char* argv[])
{
	clock_t start, stop;
	int i,j,k;

	// if user does not input matrix size, DEFAULT_SIZE is used
	if (argc == 2)
	{
		N = atoi(argv[1]);
	}
	else
		N = DEFAULT_SIZE;

	// allocate memory for the matrices
	a = (double *)malloc(sizeof (double) * N * N);
	if(!a) {printf("malloc a failed!\n");exit(999);}

	b = (double *)malloc(sizeof (double) * N * N);
	if(!b) {printf("malloc b failed!\n");exit(999);}

	c = (double *)malloc(sizeof (double) * N * N);
if(!c) {printf("malloc c failed\n");exit(999);}
init_arr(a);
init_arr(b);
zero_arr(c);

start = clock();

// do the matrix calculation c = a * b
for (i = 0; i < N; i++) {
    for (j=0; j<N; j++) {
        for (k=0; k<N; k++) {
            c[N*i+j] += a[N*i+k] * b[N*k+j];
        }
    }
}
stop = clock();

// print how long program took.
printf("%-6g\n", (double)(stop - start) / CLOCKS_PER_SEC);

// free dynamically allocated memory
free(a);
free(b);
free(c);
}

// print out a matrix
void print_arr(char * name, double array[])
{
    int i,j;
    printf("%s\n",name);
    for (i=0;i<N;i++){
        for (j=0;j<N;j++){
            printf("%9g\t",array[N*i+j]);
        }
        printf("\n");
    }
}

// initialize array to values between 0 and 9
// this is just to make the printout look better
void init_arr(double a[])
{
    int i,j;
    for (i=0; i<N;i++) {
        for (j=0; j<N;j++) {
            a[i*N+j] = (i+j+1)%10;
        }
    }
}

// initialize array entries to zero
void zero_arr(double a[])
{
    int i,j;
    for (i=0; i < N;i++ )
    for (j=0; j<N;j++ )
    a[i*N+j] = 0;
}
```

## LISTING 12-4: Using SSE instructions to optimize calculations

![](img/95510668a15e5b51abb9eb70491c7c24_406_0.png)

```
// This code should be used to replace the function main()
// from Listing 12-3.
// NOTE: this is not the BEST solution! The best solution is
// simply to build the original code with the Intel Compiler.

// We need some additional headers
#ifdef _WIN32
#include <intrin.h>
#else
#ifdef __INTEL_COMPILER
#include <pmmintrin.h>
#else
#include <xmmintrin.h>
#endif
#endif

int main(int argc, char* argv[])
{
    clock_t start, stop;
    int i, j,k;

    if(argc == 2)
    {
    N = atoi(argv[1]);
    }
    else
    N = DEFAULT_SIZE;

    // printf("Using Size %d\n", N);
    a = (double *)_mm_malloc(sizeof( double) * N * N,16);
    if(!a) {printf("malloc a failed!\n");exit(999);}

    b = (double *)_mm_malloc(sizeof( double) * N * N,16);
    if(!b) {printf("malloc b failed!\n");exit(999);}

    c = (double *)_mm_malloc(sizeof( double) * N * N,16);
    if(!c) {printf("malloc c failed!\n");exit(999);}

    init_arr(a);
```
