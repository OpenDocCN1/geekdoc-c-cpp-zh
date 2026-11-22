
## THE FOUR-STEP METHODOLOGY

Initially, parallelizing a serial program may seem fairly simple, with the user following a set of simple rules and applying common sense. But this may not always achieve the most efficient parallel program running at the expected speeds. Indeed, it is possible that faulty attempts at parallelization will actually make a program run more slowly than the original serial version, even though all parallel cores are running.

The four-step methodology, as shown in Figure 3-1, is a tried and tested method of adding parallelism to a program.

![](img/6cf231bd95f5ddb5207149d4a602ff55_87_0.png)

- 1. Analyze the serial program for opportunities to parallelize. This is probably the most important step; decisions made here will affect the final parallelized program.
- 2. Implement the parallelism using constructs from the parallel model you have chosen to use.
- 3. Debug or check if any parallel-type errors have been introduced. Is the program running correctly? Does it have threading or memory errors?
- 4. Tune the parallel application. Are all the threads doing equal amounts of work? Has an excessive overhead been introduced into the program as a result of adding parallelism?

With the exception of the debug step, you should carry out the steps on an optimized version of the application.

## EXAMPLE 1: WORKING WITH CILK PLUS

In this example, you add parallelism to a serial program using Cilk Plus. Later, you parallelize the same serial code using OpenMP.

## Obtaining a Suitable Serial Program

Not all serial programs are suitable for making parallel. Parallelization itself carries an overhead, which you must take into account when considering whether a program would benefit from being parallelized. You must test parallel programs extensively both by running them and by using analytical tools to ensure their results are the same as their serial versions.

Listing 3-1 shows the simple serial program that you’ll make parallel using the four-step methodology. This is a contrived program, put together to show parallelization problems.

The program incorporates two loops: an outer loop and an inner work loop. The outer loop is designed to run the timed inner loop several times; this reveals variations in timings caused by other background tasks being carried out by the computer. The time taken for the work loop to run is captured and reported back. The work loop itself iterates many times, with each iteration containing two further nested loops that calculate the sums of arithmetic series. The number of terms in the two series is determined by the loop count of the work loop. That is, as the work loop iteration count increases, the number of terms in the series increases, meaning that more work is required to calculate each series.

Then the inverse of the square root of each series is added to a running total; this is output at the end of the work loop. This stops the compiler from optimizing all the calculated values out of existence. Also, the output after each work loop has finished reveals the number of times the work loop has iterated, and the time taken for it to run.

![](img/6cf231bd95f5ddb5207149d4a602ff55_88_0.png)

LISTING 3-1: The starting serial program

```c
// Example Chapter 3 Serial Program
#include <stdio.h>
#include <windows.h>
#include <mmsystem.h>
#include <math.h>

const long int VERYBIG = 100000;
// *********************************************
int main( void )
{
    int i;
    long int j, k, sum;
    double sumx, sumy, total;
    DWORD starttime, elapsedtime;
// ------------------------------------------------
// Output a start message
printf( "Non Parallel Timings for %d iterations\n\n", VERYBIG );

// repeat experiment several times
for ( i=0; i<6; i++ )
{
    // get starting time
    starttime = timeGetTime();
// reset check sum & running total
sum = 0;
total = 0.0;
// Work Loop, do some work by looping VERYBIG times
for( j=0; j<VERYBIG; j++ )
{
  // increment check sum
  sum++ ;
  // Calculate first arithmetic series
  sumx = 0.0;
  for( k=0; k<j; k++ )
    sumx = sumx + (double)k;
  // Calculate second arithmetic series
  sumy = 0.0;
  for( k=j; k>0; k-- )
    sumy = sumy + (double)k;
  if( sumx > 0.0 ) total = total + 1.0 / sqrt( sumx );
  if( sumy > 0.0 ) total = total + 1.0 / sqrt( sumy );
}
// get ending time and use it to determine elapsed time
elapsedtime = timeGetTime() - starttime;
// report elapsed time
printf("Time Elapsed %ld mSecs Total=%lf Check Sum = %ld\n",
       (int)elapsedtime, total, sum );
}
// return integer as required by function header
return 0;
// ***********************************************************************
```

code snippet Chapter3\3-1.cpp

Even novice C programmers should have no problem understanding most of this program; however, it does contain a few lines of code that merit explanation. The program calls the Windows API function `timeGetTime()`, which returns the current system time in milliseconds. By calling this function before and after the main work loop, you can determine the time involved in executing the loop. The time is returned by the function in a `DWORD` type variable. Looking at the start of the program code, you can see that a number of declarations are made:

- #include <stdio.h>, to enable input and output to and from the program in the usual manner.
- #include <windows.h>, to enable `DWORD` variable types to be declared.
- #include <mmsystem.h>, because it holds the prototype of the library function timeGetTime().
- const long int VERYBIG = 100000, which sets a constant that is used to control the number of times the main work loop will repeat. This is the controlling variable, which you can alter to vary the amount of work to be carried out, and therefore the length of time taken. This is shown as 100000.

## Running the Serial Example Program

Before you undertake any parallelism, it is a good idea to build and run the existing serial version of the program. This gives a benchmark for the application and also shows what the output should look like. After parallelization, you should always check that the output of the program remains the same as for the serial version.

## Creating the Project

To create a new project in Microsoft Visual Studio, perform the following steps:

- 1. Create a new project in Microsoft Visual Studio; it should be an empty console application project with no precompiled headers. Add a new C++ code file and paste the code from Listing 3-1.
- 2. Select the Release version of the project in the drop-down box at the top of the screen (Figure 3-2).
- 3. Add an additional library so that timeGetTime() can be used. Select Project Properties and add the library name winmm.lib to the Additional Dependencies fields of the Linker Input category (Figure 3-3).
- 4. Select Project Properties and make sure Optimization is set to Maximum Speed (Figure 3-4).

> To avoid compilation errors from being produced when Cilk Plus reducers are used later in this chapter, it is important that the file extension is .cpp, not .c.

![](img/6cf231bd95f5ddb5207149d4a602ff55_90_0.png)

FIGURE 3-2: Selecting the Release configuration

![](img/6cf231bd95f5ddb5207149d4a602ff55_91_0.png)

FIGURE 3-3: Adding winmm.lib to the linker options

![](img/6cf231bd95f5ddb5207149d4a602ff55_91_1.png)

FIGURE 3-4: Optimizing for speed

## Running the Serial Version of the Code

You will be building two serial versions of the application; the first version uses the Microsoft compiler, and then the second version uses the Intel compiler.

## Using the Microsoft Compiler

You are now ready to build and run the serial example. The example program can be built using the Microsoft compiler in the usual manner. You can launch the program from within Visual Studio by pressing Ctrl+F5. Figure 3-5 shows the output, using the initial controlling constant VERYBIG set as 100000. Your output timings may be different due to differences between computer systems.
