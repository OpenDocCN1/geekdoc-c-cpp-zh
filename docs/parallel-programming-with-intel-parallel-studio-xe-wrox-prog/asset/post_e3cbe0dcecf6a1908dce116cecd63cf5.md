
## LISTING 7-11: A serial recursive function

```cpp
#include <stdio.h>
void Delay() { for (int i=0; i < 100000000; i++); }
void Work(int i)
{
    if(i > 4)
        return;
    printf("(%d\n",i);
    Work(i + 1);
    Delay();
    printf("E %d\n",i);
}
int main()
{
    int i = 0;
    Work(i);
}
```

## Cilk Plus

You can use the cilk_spawn keyword to parallelize a recursive function. In Listing 7-12, the only modification to the serial version is the addition of cilk_spawn in front of the recursive call to Work().

## LISTING 7-12: A Cilk Plus recursive function

```cpp
#include <cilk/cilk.h>
void Delay() { for (int i=0; i < 100000000; i++); }
void Work(int i)
{
    if(i > 4)
        return;
    printf("(%d\n",i);
    cilk_spawn Work(i + 1);
    Delay();
    printf("E %d\n",i);
}
int main()
{
    int i = 0;
    Work(i);
}
```

## OpenMP

The recursive OpenMP example in Listing 7-13 uses tasks. In the `main()` function, a parallel region is declared containing a single threaded brace. Within the task, a call to the `Work()` function.

The recursive call within `Work()` is encapsulated in an OpenMP task. The moment the task is created, it is free to start execution. Each recursive call results in a new task being created, which is then free to be run in parallel with any existing tasks.

```cpp
void Work(int i)
{
    if(i > 4)
        return;
    #pragma omp task firstprivate(i)
    {
        printf("%d\n",i);
        Work(i + 1);
        Delay();
        printf("%d\n",i);
    }
}

int main()
{
    int i = 0;
    #pragma omp parallel
    #pragma omp single
    {
        Work(i);
    }
}
```

## TBB

The recursive program in Listing 7-14 uses TBB tasks. The code is parallelized in three steps:

- By declaring of the `task_group` variable `g`.
- By wrapping the body of the `Work()` function in a lambda function, which is then spawned as a new task using the `g.run()` method.
- By adding a `g.wait()` barrier in `main()`, after the call to `Work()`.

```cpp
#include <tbb.h>
#include <tbb/tbb.h>
void Delay() {for (int i=0; i < 100000000; i++);}
tbb::task_group g;

void Work(int i)
{
    if(i > 4)
        return;
    g.run(
    []{
        // spawned a task
        printf("%d\n", i);
        Work(i + 1);
        Delay();
        printf("%d\n", i);
    });
}

int main()
{
    int i = 0;
    Work(i);
    g.wait(); // wait for tasks to complete
}
```

code snippet Chapter7/7-14.cpp

## PARALLELIZING PIPELINED APPLICATIONS

The software pipeline pattern mimics a common assembly line in a factory. During the manufacturing process, the object being made is passed from one station to the next, with each station being responsible for carrying out a specific task.

Figure 7-6 (a) shows a pipelined application. The complete pipeline reads a set of numbers from the file Test_data, calculates the square root of the numbers, and then stores the results in a second file, Root_data.

The pipeline consists of three phases, or steps, as shown in Figure 7-6 (b). In the first phase, GetLine reads a line of numbers from the input file. In the second step, SqRoot calculates the square root for all the numbers in the line. Finally, PutLine writes the results into an output file.

![](img/6cf231bd95f5ddb5207149d4a602ff55_234_0.png)

FIGURE 7-6: The recursive construct

## Parallel Pipelined Patterns

The relation between each pipeline stage is that of producer/consumer. The first stage, GetLine, produces data that is consumed by the second stage, SqRoot. This second stage then becomes the producer for data that will be consumed by the last stage, PutLine.

To make a pipeline parallel, you allocate each pipeline station to a separate thread. You should only consider parallelizing coarse-grained pipeline applications, where each pipeline stage is doing a reasonable amount of work.

Within a particular pipeline stage you may also be able to introduce parallelism. In the example used in this chapter, stages 1 and 3 use file I/O and are therefore kept serial. The middle stage, however, performs calculations that are independent of each other, so parallelism can be added here. Figures 7-7 and 7-8 show two different approaches you can take to parallelizing the middle stage:

- In Figure 7-7, a single consumer/producer is threaded, so the contents of the current line are manipulated in parallel.
- In Figure 7-8, multiple consumer/producers are spawned, and so can manipulate multiple lines at the same time.

The thread IDs in the two diagrams are not significant; they merely indicate that the different pipeline stages are running on different threads or parallel strands.

When parallelizing a pipelined application, you have to take care how you pass the data between the different stages. In the serial version (see Listing 7-15), a single array is used to hold the current line. Once the pipeline is made parallel, several lines may need to be queued or stored, so they can be manipulated in parallel without causing data races.

![](img/6cf231bd95f5ddb5207149d4a602ff55_235_0.png)

![](img/6cf231bd95f5ddb5207149d4a602ff55_236_0.png)

FIGURE 7-8: Using multiple consumer/producers

The parallel examples in this chapter simply make the LineIn and LineOut arrays two-dimensional so that each line has its own storage area. Another approach to storing the data that is passed along the pipeline is to dynamically allocate separate variables for each line as they are read in. Once the data has been consumed, the variable can then either be freed or passed back to the first pipeline for reuse.

The two parallel examples are based on OpenMP and TBB. There is no Cilk Plus example, but you can find an example of a pipelined application at http://software.intel.com/en-us/articles/a-parallel-bzip2/.

## The Serial Version

Listing 7-15 shows the serial version of the pipelined application. The outer for loop in main() applies the three pipeline stages, one line at a time.

- In the first stage, a line of the file Test.data is read, and the data is placed in the array LineIn.
- The second stage of the pipeline calculates the square root of all the integers stored in LineIn. Rather than using a library call to calculate the square root, a slower, hand-rolled sqroot() function is used. Using this slower function helps to give the pipeline sufficient work to do, which is helpful for demonstration purposes. The results of the square root operation are stored as floats in LineOut.
- The last stage of the pipeline writes the results held in LineOut to the file Root.data.

## LISTING 7-15: A serial pipelined application

```cpp
#include <stdio.h>
#include <stdlib.h>

#define LINE_LENGTH 8000
#define NUM_LINES 100
#define NUM_ENTRIES LINE_LENGTH * NUM_LINES

int LineIn[LINE_LENGTH];
float LineOut[LINE_LENGTH];

float sqroot(int n)
{
    float i, x2;
    float x1 = 2;
    while (i*i<=n )
    x1=0.1;
    i = x1;
    for(int j=0; j<10; j++)
    {
    x2 = n;
    x2 = x2/x1;
    x2 = x2+x1;
    x2 = x2/2;
    x1 = x2;
    }
    return x2;
}

int main()
{
    FILE *pFile = fopen("..\\Test.Data","r");
    if(!pFile) { printf("Couldn't open Test.Data"); exit(999); }
    FILE *pOutputFile = fopen("Squared.Data","w");
    if(!pOutputFile) { printf("Couldn't open Squared.Data"); exit(999); }

    // for every line in file ...
    for (int i = 0; i < NUM_LINES; i++)
    {
    // Pipeline STAGE 1
    for (int j = 0; j < LINE_LENGTH; j++)
        fscanf(pFile, "%d", &LineIn[j]);
    // Pipeline Stage 2
    for (int j = 0; j < LINE_LENGTH; j++)
    LineOut[j]=sqroot((float)LineIn[j]);

    // Pipeline Stage 3
    for (int j = 0; j < LINE_LENGTH; j++)
    fprintf(pOutputFile,"%f ",LineOut[j]);
    fprintf(pOutputFile,"\n");
    }

    fclose(pFile);
    fclose(pOutputFile);
    return 0;
}
```

## OpenMP

Listing 7-16 implements a pipeline using OpenMP. You will see that

- The first and third stages of the pipeline need to run on single threads because of the file I/O operations that are serial in nature.
- The second stage of the pipeline uses a single consumer/producer. The processing of the individual numbers in the LineIn array is performed in parallel using the #pragma omp for construct.
- The nowait clauses in the first and third stages are added to improve performance.
- The arrays LineIn and LineOut that are used to pass data from the different pipeline stages are converted to a two-dimensional array so that each line can be manipulated without causing a data race.
- The first line from the file is read before the start of the parallel region and the subsequent reads fetch the line number i + 1.

![](img/6cf231bd95f5ddb5207149d4a602ff55_238_0.png)

## LISTING 7-16: An OpenMP pipelined application

```cpp
int main()
{
    FILE *pFile = fopen("..\\Test.Data", "r+");
    if (!pFile) { printf("Couldn't open Test.Data"); exit(999); }

    FILE *pOutputFile = fopen("OpenMP_Squared.Data", "w");
    if (!pOutputFile) { printf("Couldn't open OpenMP_Squared.Data"); exit(999); }

    // preload line 0
    for (int j = 0; j < LINE_LENGTH; j++)
        fscanf(pFile, "%d", &LineIn[0][j]);

#pragma omp parallel
{
    for (int i = 0; i < NUM_LINES; i++)
    {
        // Pipeline STAGE 1
#pragma omp single nowait
        {
            // start reading the next line
            // Don't read beyond end
        }
    }
}
```
