
## LISTING 6-1 (continued)

```
int intercount = 0;

float maxtix = (float)maxIteration;
while(1) {
    intercount++;
    float temp = zr * zi;
    float zr2 = zr * zr;
    float zi2 = zi * zi;
    zr = zr2 - zi2 + r;
    zi = temp + temp + i;
    if (zi2 + zr2 > maxtix) {
        intercount += 256*iterationcount/maxtix;
        if (intercount > maxIteration)
            return (float)1.0;
    }
    return 1;
}

void SetZ( int i, int j, float xinc, float yinc )
{
    zr[i][j] = (float) -1.0*deltaX/2.0 + xinc * i;
    zi[i][j] = (float) 1.0*deltaY/2.0 - yinc * j;
    zcolor[i][j] = CalcMandelbrot(zr[i][j], zi[i][j] ) / 1.0001;
}

void Mandelbrot ()
{
    float xinc = (float)deltaX/(maxI-1);
    float yinc = (float)deltaY/(maxXI-1);
    for( int i=0; i<maxI; i++ )
    for (int j=0; j<maxXI; j++) {
        SetZ(i, j, xinc, yinc);
    }
}
```

code snippet Chapter6\mandelbrot.cpp

## mandelbrot.h

```
#ifndef _MANDEL_H_
#define _MANDEL_H_
const int factor = 8;
const int maxThreshold = 96;
const int maxIteration = 500;
const int maxI = 1024 * factor;
const int maxXI = 1024 * factor;
const float deltaX = 4.0;
const float deltaY = 4.0;
```

```
extern float zr[maxI][maxXI], zi[maxI][maxXI];
extern float zcolor[maxI][maxXI];

void Mandelbrot ();
void WriteMandelbrot ();
#endif
```

code snippet Chapter6\mandelbrot.h

## ppm.cpp

```
#include <fstream>
#include "mandelbrot.h"

// write to a PPM file.
void WriteMandelbrot ()
{
    std::ofstream ppm_file("default.ppm");
    ppm_file << "P6 " << maxI << " " << maxXI << " " << 255 << std::endl;

    unsigned char red, green, blue; // BLUE - did minimal work
    for (int i=0; i<maxI; i++) {
        for (int j=0; j<maxXI; j++) {
            float color = (float)zcolor[i][j] ;
            float temp = color;
            if (color >= .999999)
            {
                red = 255 ; green = 255; blue = 255;
            }
            else
            {
                red = 0 ; green = 0; blue = 0;
            }
            // write to PPM file
            ppm_file << red << green << blue;
        }
    }
}
```

code snippet Chapter6\ppm.cpp

## wtime.c

## LISTING 6-1 (continued)

```
#ifdef _WIN32
#include <windows.h>
double wtime()
{
    LARGE_INTEGER ticks;
    LARGE_INTEGER frequency;
    QueryPerformanceCounter(&ticks);
    QueryPerformanceFrequency(&frequency);
    return (double)(ticks.QuadPart/(double)frequency.QuadPart);
}
#else
#include <sys/time.h>
#include <sys/resource.h>
double wtime()
{
    struct timeval time;
    struct timezone zone;
    gettimeofday(&time, &zone);
    return time.tv_sec + time.tv_usec*1e-6;
}
#endif
```

code snippet Chapter6/wtime.c

## SUMMARY

This chapter described several methods of finding hotspots within an application. In practice you would probably want to use a combination of the methods to get best results. The identification of the hotspots is essential if you want to avoid wasted effort in attempting parallelism of any existing code.

It is very easy to apply parallelism at every opportunity you see within the code — for example, at every loop. However, many of these loops may not be invoked often enough nor do enough work, to make the effort of their parallelism worthwhile. Some loops that are tempting to parallelize may not really contribute much to the overall run time.

Finding the parallelization opportunities within your code is the goal of Hotspot analysis. It is an essential first step in adding parallelism to your code. Without this knowledge of your program, you are in danger of making code parallel without seeing any improvement in performance.

Having found the hotspots, the next steps are to implement the parallelism, check for errors, and, finally, tune the threaded application. The next chapter shows how to use different programming models to implement parallelism.

## Implementing Parallelism

### WHAT'S IN THIS CHAPTER?

- Parallelizing loops
- Parallelizing sections and functions
- Parallelizing recursive functions
- Parallelizing pipelined applications
- Parallelizing linked lists

There are a number of different ways to add parallelism to a program, Figure 7-1 shows how you can use Intel Parallel Studio XE to make your code parallel by using:

- Libraries, such as the Math Kernel Library (MKL) and the Integrated Performance Primitives (IPP) library.
- Automatic parallelism, asking the compiler to automatically parallelize your code using the /Qparallel option; you can also use the guided auto-parallelization of the compiler (enabled with the /Qguide option) to help tune the about auto-parallelism in Chapter 6, "Where to Parallelize."
- Programmatic parallelism, adding parallel constructs to your code using Cilk Plus, OpenMP, and TBB, or native threads (POSIX or WIN32).

![](img/95510668a15e5b51abb9eb70491c7c24_214_0.png)

FIGURE 7-1: Adding parallelism using Intel Parallel Studio XE

This chapter shows how to add parallelism to five of the more common serial code patterns: loops, sequential code, recursive functions, pipelined applications, and linked lists. For each pattern, examples are shown using Cilk Plus, OpenMP, and TBB. The MKL, IPP, and native threading examples are not discussed.

Note that the chapter is not a full treatise for each of these parallel languages. The focus here on is how you can quickly and easily introduce parallelism into your code.

> You already know from reading Chapter 1, "Parallelism Today," that adding parallelism to legacy or preexisting code is one of the biggest challenges that the software industry faces. In line with this challenge, the examples in this chapter assume you have already written some code and want to make it parallel. What isn’t covered is how to design a new parallel program from scratch.

## C OR C++, THAT IS THE QUESTION

One implementation detail can have a big impact on which parallel construct you decide to use—C or C++.

Cilk Plus and TBB are very C++ friendly, whereas OpenMP is not. Table 7-1 gives some suggestions on which parallel models to use depending on how C++-like your code is.

## TABLE 7-1: Parallel Model Suggestions

| SOURCE CHARACTERISTIC | CILK PLUS | TBB | OPENMP |
|---|---|---|---|
| .c | Y | N | Y |
| .cpp, but code is really C | Y | Y | Y |
| .cpp files, using C++ features | Y | Y | N |

Other factors that might influence which mode you choose include:

- When using Cilk Plus in .c files, Cilk reducers are awkward to use, requiring use of many C macros.
- Multiple OpenMP programs running on the same system do not always share the threading resources very well, and can lead to oversubscription.
- TBB is heavily C++ oriented. Use TBB only if you are comfortable with concepts such as classes and templates and operator overloading. Having said that, you will easily understand most of the TBB examples in this chapter even if you are uncomfortable with C++.

## TAKING A SIMPLE APPROACH

All three of the programming models used in this chapter — Cilk Plus, OpenMP, and TBB — support different levels of complexity and abstraction. The intention of this chapter is to keep to a higher level of abstraction as possible by:

- Thinking in terms of tasks, not threads. All the programming examples concentrate on what work needs to be done without being concerned about threads. Emphasis is on work-sharing and relying on automatic scheduling. The question “How many threads do I have?” is not asked.
- Using lambda functions rather than body objects (TBB specific). When TBB was first released, the snippets of parallel code had to be embedded within new C++ classes, which in turn were used to create body objects. Since the introduction of the C++11 standard, you can now use lambda functions instead for many of the TBB templates. This reduces the amount of boilerplate code you have to write, leading to much simpler code.
- Keeping it simple. There is no attempt made to describe solutions that are complex. All the examples use high-level abstractions, avoiding anything that is intricate. If your parallel programming requires that you have a fine level of control, or if you need to use a different kind of scheduling, the higher-level parallel abstractions used in the examples may not suit your requirements.
- The code examples are ANSI C-like rather than fully blown C++. If you are passionate about writing good C++ programs, this will no doubt annoy you. The reason for doing this is so that the code can be accessible to non-C++ programmers. The code examples here are fairly easy to classify (as in writing C++).

This chapter is not intended to teach you everything about Cilk Plus, OpenMP, or TBB. You can read more on how to deal with data races in Chapter 8, “Checking for Errors,” and more on scheduling and tuning in Chapter 9, “Tuning Parallel Applications.”

## THE BEAUTY OF LAMBDA FUNCTIONS

Lambda functions are included in the C++11 standard (formerly known as C++0x) and provide a means of declaring the body of a function in-place. They are sometimes referred to as anonymous functions or functors.

Figure 7-2 shows the syntax of a lambda function. Within the body of the function you can refer to external variables; the capture_mode options define how these variables get their values.

```
[capture_mode](formal_parameters) -> return_type (body)
```

![](img/95510668a15e5b51abb9eb70491c7c24_216_0.png)
