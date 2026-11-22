
## LISTING 16-1: Wrapper code for the Cilk Plus holder

```
#include <cilk/holder.h>
#include "dryr.h"
template <typename T>
class my_holder
{
private:
    cilk::holder<T> m_holder;
public:
    T & operator--() { return m_holder(); }
    my_holder<T> & operator=(const T &rhs) { m_holder() = rhs; return *this; }
    my_holder<T>& operator+=(const T &rhs) { m_holder() += rhs; return *this; }
    T * operator->() { return &m_holder(); }
    operator T () { return m_holder(); }
    void operator **() { m_holder() **; }
};
```

In the benchmark code, the only changes that have to be made are to change the declaration of the shared variables. For example, in the following code snippet, the original global variables are replaced with holder wrappers of the same name:

```
#if 0
    // original globals
    Rec_Pointer
    Int
    Bool
    Count
#else
    my_holder<Rec_Pointer>
    my_holder<Int>
    my_holder<Bool>
    my_holder<Count>
#endif
    Ptr_Glob, Next_Ptr_Glob;
    Int_Glob;
    Bool_Glob;
    Ch1_Glob, Ch2_Glob;
    Int_Loc;
    // ...
    Ptr_Glob, Next_Ptr_Glob;
    Int_Glob;
    Bool_Glob;
    Ch1_Glob, Ch2_Glob;
```

Arrays require slightly more complicated treatment, because you cannot return an array in C/C++. Some of the derived classes in the cilk::holder class expect to return objects, so arrays need to be encapsulated.

Listing 16-2 shows how single-dimensional arrays are handled. A similar holder will also need to be constructed for two-dimensional arrays (see holder.h in the example project).

## LISTING 16-2: An array holder

```
template <typename T, int SZ>
struct CArrayOneDimension
{
    T Data[SZ];
};

template <typename T, int S2>
class array_holder
{
private:
    cilk::holder<CArrayOneDimension<T, S2>> m_holder;
public:
    operator T* () { return m_holder().Data(); }
};
```

Listing 16-3 shows the declaration of the original global variable Arr_1_Glob with the new holder version underneath:

## LISTING 16-3: A two-dimensional array holder

![](img/6cf231bd95f5ddb5207149d4a602ff55_518_0.png)

// int Arr_1_Glob [50];
array_holder<int, 50> Arr_1_Glob;
template <typename T, int S21, int S22>
struct CArrayTwoDimension
{
    T Data[S21][S22];
};
template <typename T, int S21, int S22>
class array_2_holder
{
private:
    cilk::holder<CArrayTwoDimension<T, S21, S22>> m_holder;
public:
    operator Arr_2_Dim &() { return m_holder().Data(); }
    T* operator[](const T x) { return m_holder().Data[x]; }
};

## Initializing the Global Variables

The original initialization code for the global variables sits outside the main for loop. To make the initialization be on a per-thread basis, the code is moved to sit inside the new parallel loop (see the following code snippet). One new holder variable, my_holder<bool> bInitialized, is introduced outside the loop. On instantiation all the different worker views of the variable will be automatically initialized to false. As each new Cilk Plus worker enters the loop for the first time, it will see that bInitialized is false, and therefore execute the initialization code. On subsequent iterations of the loop by the same worker, the initialization code will not run because its view of bInitialized will have been set to true.

In the same code snippet, you can see that the local variables are moved from the top of the main() function to be within the cilk_for loop. This has the desired effect of making the variables thread-specific.

```
my_holder<bool> bInitialized;
cilk_for(int Run_Index = 1; Run_Index < Number_OfRuns+1; ++Run_Index)
{
    // locals moved from beginning of main
    One_Fifty Int_1_Loc;
    REG One_Fifty Int_2_Loc;
    //... etc
    // move initialization into loop
    if(!bInitialized)
    {
        Next_Ptr_Glob = (Rec_Pointer) malloc (sizeof (Rec_Type));
        Ptr_Glob = (Rec_Pointer) malloc (sizeof (Rec_Type));
        // ... etc
        bInitialized = true;
    }
    // ... rest of for loop
}
```

## The Results

Figure 16-16 shows the results of the Cilk Plus version. The performance dips, because the number of threads is the same as the number of cores available on the workstation that was used.

![](img/6cf231bd95f5ddb5207149d4a602ff55_519_0.png)

FIGURE 16-16: The performance using Cilk Plus

## Is It Successful?

In one word, yes (well, almost yes). The performance is still less than the serial version, but the programming is scalable, with a decent rate of change; the editing effort on the original source files is minor; and the fact that the shared variable references stay exactly as they are (you only change the declarations of the variables) makes this solution extremely attractive.

## ACTIVITY 16-6: USING CILK PLUS WRAPPERS

In this activity you perform a system-wide analysis to see how well the programs are running on your machine. You can run this activity on Linux or Windows.

- 1. Navigate to the 16-6-CILKHOLDER folder:
  - cd 16-6-CILKHOLDER

- 2. Repeat steps 2 to 6 of Activity 16-1.

## OVERVIEW OF THE RESULTS

The main interest in the results of the different parallelization efforts is performance and editing effort. Ideally, there should be a performance improvement without having to completely rewrite the original source code.

## Performance

You can use two metrics — speedup and scalability — to measure an application's performance. The speedup metric is expressed by the number of Dhrystones executed in one second. Scalability can be observed by plotting a graph of the improved speed as the number of threads is increased.

Figure 16-17 shows how many Dhrystones per second were executed in the main for loop of the benchmark program; the bigger the figure, the better the performance. You can see the following:

![](img/6cf231bd95f5ddb5207149d4a602ff55_520_0.png)

FIGURE 16-17: The Dhrystone results of the parallelized benchmark

- The serial version (the top line on the graph) runs better than any of the parallel versions. The root cause of this is the lack of sufficient work being executed in the Dhrystone tests, combined with the excessive use of shared variables.

- The best performing parallel version is the one using Cilk Plus holders.

- > The two most scalable solutions are the Cilk Plus holders and the OpenMP duplicated variables.

- > The OpenMP version using synchronization does not scale and has terrible performance.

## Editing Effort

One of the goals of this exercise was to keep any code changes to a minimum. The benchmark is quite small, so the total coding effort is quite small. Table 16-4 shows the number of words that were changed in adding the parallelism. Because the main measure should be how much the original code has been changed, the new files that have been added have not been included in Changes column.

| BUILD | WORDS | CHANGES | NEW FILE |
|---|---|---|---|
| ORG | 48000 | 0 | 0 |
| HOLDER* | 49334 | 105 | 149 |
| WRAPEVERYTHING* | 4979 | 112 | 159 |
| OMP | 4894 | 114 | 0 |
| CPP | 4871 | 171 | 0 |
| OMP-DUP | 4938 | 302 | 0 |

*Compared to CPP file

You can see the following:

- > The solution that required the fewest changes to the original legacy code (if you ignore the effort of making the benchmark a C++ file) is the HOLDER project.

- > The OMP-DUP has the highest number of changes.

- > If you consider the cost of changing a project to C++, the projects needing the fewest changes are WRAPEVERYTHING and OMP.

## SUMMARY

Adding parallelism to legacy code is not easy; indeed, the examples you saw in this case study show how hard it can be. Given a sufficient workload, it should be possible to incrementally parallelize your old code, using tools such as Amplifier XE and Inspector XE to help verify that the parallelism is correct and optimal. Cilk Plus holders stand out as an interesting way of dealing with global variables without demanding many changes to the original source code.

The case study in the next chapter shows you how to parallelize a program for finding duplicate code blocks using Intel Parallel Advisor XE.
