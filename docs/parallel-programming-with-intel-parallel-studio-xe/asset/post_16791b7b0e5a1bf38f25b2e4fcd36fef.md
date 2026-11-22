
## SUMMARY

This chapter showed how you can use Amplifier XE to help tune a parallel program. Using Amplifier XE's predefined analysis types, you can quickly find out how much concurrency your program exhibits and observe how well any synchronization objects are performing.

The examples in the chapter used OpenMP, but you can use Amplifier XE to profile Cilk Plus, TBB, and native threading code as well.

The next chapter shows how to model parallelism in your code using Intel Parallel Advisor.

![](img/95510668a15e5b51abb9eb70491c7c24_310_0.png)

## Parallel Advisor–Driven Design

### WHAT'S IN THIS CHAPTER?

- Using Parallel Advisor
- Surveying the application
- Adding annotations
- Assessing suitability
- Checking for correctness
- Moving from annotations to parallel implementations

This chapter introduces a parallel development cycle that uses Intel Parallel Advisor. Advisor helps programmers become more productive, because it reveals the potential costs and benefits of parallelism by modeling (simulating) this behavior before programmers actually implement the parallelism in their code.

### USING PARALLEL ADVISOR

The problem that Advisor helps you solve is to parallelize existing C/C++ programs to obtain parallel speedup. Advisor's value is increased productivity; it enables you to quickly and easily experiment with where to add parallelism so that the resulting program is both correct and demonstrates effective performance improvement. The experiments are performed by modeling the effect of the parallelism, without adding actual constructs.

Advisor is a time-tested methodology for successfully parallelizing code, along with a set of tools to provide information about the program. Advisor has several related personas:

- A design tool that assists you in making good decisions to transform a serial algorithm to use multi-core hardware
- A parallel modeling tool that uses Advisor annotations in the serial code to calculate what might happen if that code were to execute in parallel as specified by the annotations inserted by the user
- A methodology and workflow to educate users on an effective method of using parallel programming

The objective of parallelization is to find the parallel program lurking within your serial program. The parallelism may be hiding due to the serial program being over-constrained — for example, having read-write global variables that cause no problems for serial code but inhibit parallelism.

Advisor is not an automatic parallelization tool. It is aimed at code that is larger and messier than simple loop nests. Instead, it guides you through the set of decisions you must make, and provides data about your program at each step. In summary, Advisor provides a lightweight methodology that allows you to easily experiment with parallelism in different places.

Your parallel experiments with Advisor may all fail, which can be a blessing in disguise — you can avoid wasting time trying to parallelize an inherently serial algorithm. You may need to investigate alternative algorithms that can be parallelized, or just leave your program serial and investigate serial optimizations.

### Who can use Advisor?

- Architects — To design where introducing parallelism will provide the best return on investment (ROI): improved performance for a reasonable development cost.

- Developers — To discover opportunities for parallelization and modify the program to make it parallel-ready. A program is parallel-ready when there is a predicted parallel speedup and no predicted data-sharing (correctness) issues exist.

The key technology in Advisor is the use of parallel modeling of the serial program. You don't actually add parallelism to your code — you just indicate where you want to add it and the Advisor tools model how that parallel code would behave. This is a huge advantage over having to immediately add parallel constructs. Your still-serial program doesn't crash or produce incorrect results because of incorrect and likely nondeterministic parallel execution (such as unprotected data sharing among tasks). Test suites generate identical results, because your serial program will not show nondeterminism caused by parts of the program running in different orders due to parallelism. This also enables you to refactor your program to remove data-sharing errors and make it parallel-ready, while it is still serial.

Advisor does have some disadvantages, compared with plunging ahead and immediately adding parallel constructs:

- You have to add annotations to describe where you want to experiment with parallelism. Later, you convert them to parallel constructs.

- Analyzing (modeling) the correctness of the pretend tasks' use of shared memory can be significantly slower than the program's normal execution time. Not only do you use a Debug build, but the Correctness tool also must instrument and track every load and store as the program runs to detect these kinds of errors. But it has the advantage of relatively quickly finding problems that are otherwise difficult to uncover using traditional debugging techniques.

- The tools analyze your running program, so they tell you only about parts of the program that are actually executed. However, you would encounter this same limitation by attempting to introduce parallelism immediately.

### Understanding the Advisor Workflow

Intel Parallel Advisor guides you through a series of steps (see Figure 10-1). In practice, programmers usually move back and forth between some of the steps until they achieve good results.

![](img/95510668a15e5b51abb9eb70491c7c24_312_0.png)

FIGURE 10-1: The five-step Advisor workflow

The Advisor Workflow tab guides you through these steps, highlighting the current step in blue (see Figure 10-2). The Start buttons are used to launch current analysis, and the Update buttons are used to re-run an analysis tool. You can view the results by pressing the blue right arrow button.

The following five basic steps help you find hidden parallel programs:

1. Use the Survey tool to determine where your program spends most of its time.
2. Insert Advisor annotations into your source code, which indicate to the Advisor tools where you might like to use parallelism.
3. Use the Suitability tool to determine whether these locations will provide suitable parallel speedups.
4. Use the Correctness tool to discover which data dependencies and shared data problems will occur with this parallelism, and then fix them. Can you correctly tear a parallel program out of the serial one? If you modify the annotations or source code, you need to run the Suitability and Correctness tools again.
5. Convert your serial program to a parallel program by replacing annotations with parallel constructs.

![](img/95510668a15e5b51abb9eb70491c7c24_312_1.png)

FIGURE 10-2: The Advisor Workflow tab

Now that you have a parallel program, you can apply the rest of Parallel Studio.

You can follow several strategies for investigating multiple parallel region (site) opportunities:

- Depth-first — Take a region through all steps before picking another region; you can focus on the behavior of one region of code.

- Breadth-first — Take all regions through the steps together; you can focus on the purpose and information provided by each tool.

- Modified depth-first — Take each region through the final correctness checking step, and then convert all regions to parallel constructs together; your program remains serial for as long as possible, preserving the benefit of identical test suite results.

### Finding Documentation

Advisor provides copious documentation, which you can access in one of the following ways:

- Help ➤ Intel Parallel Studio 2011 ➤ Parallel Studio Help ➤ Advisor Help

- Help ➤ Intel Parallel Studio 2011 ➤ Getting Started ➤ Advisor Tutorial

- The Workflow tab and its hot links into Advisor help

- Visual Studio context-sensitive F1 help

- Right click in any Advisor report, and choose “What should I do next?”

### Getting Started with the NQueens Example Program

This chapter uses the NQueens example program that ships with Advisor to demonstrate how Advisor works. Listing 10-1 shows the two functions, setQueen() and solve(), that are the focus of the analysis.

```
LISTING 10-1: The setQueen() and solve() functions

void setQueen(int queens[], int row, int col)
{
    int i = 0;
    for (i=0; i<row; i++) {
        // vertical attacks
        if (queens[i]==col)
            return;
        // diagonal attacks
        if (abs(queens[i]-col) == (row-i) )
            return;
    }
    // column is ok, set the queen
    queens[row]=col;
    if (row==g_nsize-1)
    {
```
