![](bbox=[0.3, 0.08, 0.85, 0.2])

**FIGURE 6.13** (a) To accomplish getStartDay, you need getTotalNumberOfDays. (b) The getTotalNumberOfDays problem is refined into two smaller problems.

![](bbox=[0.35, 0.29, 0.8, 0.57])

**FIGURE 6.14** The structure chart shows the hierarchical relationship of the subproblems in the program.

# ## 6.15.2 Top-Down or Bottom-Up Implementation

Now we turn our attention to implementation. In general, a subproblem corresponds to a function in the implementation, although some subproblems are so simple that this is unnecessary. You must decide which modules to implement as functions and which to combine in other functions. Such decisions should be based on whether the overall program will be easier to read because of your choice. In this example, the subproblem readInput can be simply implemented in the main function.

top-down implementation bottom-up implementation stub

You can either use a “top-down” or a “bottom-up” implementation. The top-down approach implements one function at a time in the structure chart from top to bottom. Stubs can be used for the functions waiting to be implemented. A stub is a simple, but incomplete, version of a function. Usually a stub displays a test message indicating that it was called, and nothing more. The use of stubs enables you to test invoking the function from a caller. Implement the main function first, then use a stub for the printMonth function. For example, let printMonth display the year and the month in the stub. Thus, your program may begin like this:

```
#include <iostream>
#include <iomanip>
using namespace std;
```