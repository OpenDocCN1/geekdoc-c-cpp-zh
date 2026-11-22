You can follow several strategies for investigating multiple parallel region (site) opportunities:

+   > Depth-first — Take a region through all steps before picking another region; you can focus on the behavior of one region of code.

+   > Breadth-first — Take all regions through the steps together; you can focus on the purpose and information provided by each tool.

+   > Modified depth-first — Take each region through the final correctness checking step, and then convert all regions to parallel constructs together; your program remains serial for as long as possible, preserving the benefit of identical test suite results.

# Finding Documentation

Advisor provides copious documentation, which you can access in one of the following ways:

+   > Help ➤ Intel Parallel Studio 2011 ➤ Parallel Studio Help ➤ Advisor Help

+   > Help ➤ Intel Parallel Studio 2011 ➤ Getting Started ➤ Advisor Tutorial

+   > The Workflow tab and its hot links into Advisor help

+   > Visual Studio context-sensitive F1 help

+   > Right click in any Advisor report, and choose “What should I do next?”

# Getting Started with the NQueens Example Program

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