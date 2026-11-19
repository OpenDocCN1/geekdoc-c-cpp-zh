```
if new_one
i = i + 1;
} // end if
} // end if
} // end main loop
// f7
```

Note that straight lines without branches do not contribute to branching. We can simplify the branching using the reduced program graph, which is shown in Figure 6.2. A reduced program graph is obtained from a program graph by collapsing all nodes that have only one arrow emanating from them.

We can see from the reduced program graph in Figure 6.2 that there are four logical branches in the code and that each of them must be tested. Even the simple error state due to the input of a negative integer must be tested. A very common programming error is to simply print the error message and not set the function's return value to communicate the error to a calling function or routine.

It is important to distinguish between branches of decision statements and the number of execution paths in a program. A program will always have a finite number of branches, but the number of potential execution paths can be much larger. The number can be infinite, as illustrated by the simple example

```
i = 0;
while (i > 0)
{
i = i +1
do_something();
}
```

![](bbox=[0.3, 0.62, 0.68, 0.88])

FIGURE 6.2 The reduced program graph for the code in Example 6.1.