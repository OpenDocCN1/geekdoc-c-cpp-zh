
## 5.6 SOME CODING METRICS

Since software engineering is, after all, an engineering discipline, measurement is an important activity. In this section, we will describe several issues associated with measurement of source code.

Since our major software project develops a tool to measure the size of software source code, we will not consider size metrics in this section. Instead, we will consider two commonly used types of metrics: control flow metrics, which attempt to describe the possible execution paths of a program, and coupling metrics, which treat the interfaces between program subunits. We will describe control flow metrics first.

The McCabe cyclomatic complexity metric (McCabe, 1976) measures the complexity of the flow of control within source code. The metrics process creates a representation of the control flow graph of a program based on Euler's formula for the number of components in a graph. All statements in a program are considered vertices of a graph. Edges are drawn between vertices if there is direct connection between two statements by a loop, conditional branch, call to a subprogram, or if the statements are in sequential order. McCabe's metric is E - V + 2P, where E is the number of edges, V is the number of vertices, and P is the number of separate parts (the number of subprograms called), including the main program.

The cyclomatic complexity metric essentially reduces to the total number of logical predicates plus 1. As such, it is invariant under changes of names of variables and under changes of the ordering of arguments in expressions. This metric is also invariant under any changes in the format of the control structure. Thus, changing a while-loop from the form

```
while (ifound)
{
...
}
```

to one of the form

```
while (found != 0)
{
...
}
```

leaves the McCabe cyclomatic complexity unchanged.

Each of these program fragments has a graph similar to the one shown in Figure 5.8. Each of these graphs has three relevant vertices (nodes), corresponding to the three identified lines in the program. There are also three edges in each graph. Therefore, both of these two loops have a McCabe cyclomatic complexity of 3 - 3 + 2, or 2. Adding nonbranching statements between the braces adds 1 to both the count of vertices and the count of edges, leaving the value of this metric unchanged. Note that changing a while-loop to an equivalent do-while-loop also leaves this metric invariant.

![](img/6aa418b527f154149be108dbc7a8d173_273_0.png)

FIGURE 5.8 A portion of a program graph.

Here is an example of why this cyclomatic complexity metric is important. A 2008 Enerjy Co. study analyzed open source Java applications and found a strong correlation between high cyclomatic complexity and the probability of software faults:

- Classes with a combined cyclomatic complexity of 11 had a fault probability of 0.28.
- Classes with a combined cyclomatic complexity of 74 had a fault probability of 0.98.

The reason for this correlation was the much higher cyclomatic complexity represented more execution paths to be tested, and not everything was tested.

I encountered another example of this on a visit to HP's Medical Products Group in Waltham, Massachusetts, several years ago. (This is now part of Agilent.) I learned about a policy that anyone who created a source code module with a cyclomatic complexity greater than ten had to arrange a formal meeting with management to explain why the source code was so complex. Needless to say, everyone tried to avoid these meetings and so the source code was always simplified.

The cyclomatic complexity metric considers only control flow, ignoring the complexity of the number and occurrence of operators and operands, or the general program structure and, thus, cannot be a complete measure of program complexity. However, the cyclomatic complexity can be applied to an entire program, to a single file, or to a single module. It can also be applied to detailed designs and to the PDL (program design language) before a module is coded. It is one of the few metrics that can be applied at several places in the life cycle. Halstead's Software Science metric is based on counts of operators and operands (1976).

We now consider coupling metrics. In the simplest case considered here, coupling metrics are based on a count of the number of arguments and global variables that can be accessed by a function. A more refined analysis distinguishes between arguments and global variables that can be modified within a module, control the flow of a module, or are merely used as data sources. See Section 5.5 for a detailed discussion of coupling metrics. Note that the SANAC system, whose text-based user interface was shown in Figure 4.16 when we discussed user interfaces in Section 4.11 (see Chapter 4), described a system that developed these metrics for programs in the Ada programming language.

We now consider metric based on the published interface between functions and subroutines. Specifically, we consider the arguments sent to each function or subroutine. The BVA metric (Leach, 1997) is based on an assessment of the number of cases required for testing of a module based on its interface and results from testing theory that indicate that logical errors in software are most likely to occur at certain boundary values in the domain of the software. It is a measurement of modularity and testability. The BVA values associated with a function's arguments are defined as follows:

- Arguments of type Boolean are given a weight of 2 (true, false).
- Arguments of type int are given a weight of 5 (MININT, -1, 0, 1, MAXINT).
- Arguments of type float are given a weight of 5 (MINFLOAT, -1.0, 0.0, 1.0, MAXFLOAT).
- Arguments of type struct are given a weight that is the product of the weights of the components.
- Arguments of type pointer are given a weight of one plus the type of the object pointed to.
- Arguments of type array are given a weight of two plus the type of the element in the array. (The difference in treatment of arrays and pointers is a reflection of common usage, not syntax, since arrays and pointers are the same idea in C.)
- Global variables that are visible to a function are treated the same way as function arguments.
- For a function with multiple arguments, the BVA value is the product of the BVA values associated with the individual arguments.
- For a file, the BVA value is the sum of the BVA values of the individual functions.

We chose to omit qualifiers such as long, short, or unsigned since the first two do not change the BVA value. The qualifier unsigned restricts the integer to be nonnegative. This is a small decrease in the BVA value; we chose to ignore it because the qualifier is rarely used and is often used incorrectly. We would use a weight of three (0, 1, MAXINT) for function arguments with the type classification NATURAL in the Ada programming language, since the proper use of this type is more likely to be enforced by an Ada compiler.

The storage class qualifiers static, register, and extern were also ignored in our BVA computations, since they specify where and how the data type is stored, not what the set of possible values is.

As an example of the calculation of this metric, consider the C code implementation of the following stack:

```
struct stack
{
    int ITEM[MAXSTACK];
    int top;
};
```

There are two fields in this structured data type: an array of fixed size whose name is ITEM and whose entries are integers, and an integer variable named top. Any function that uses a parameter of this stack data type has to consider the two fields. The second field, top, has an infinite range (if we ignore the construction of a stack) and has several likely candidates to select for black-box testing. The five cases that we use are: -1, 0, 1, MAXSTACK, MAXSTACK + 1, assuming that top takes only values either inside or near the range of index values.

The array indices are tested at the upper and lower bounds plus or minus 1; the test cases are 0, 1, 2, MAXSTACK - 1, MAXSTACK, MAXSTACK + 1. Thus the total number of test cases to be added to the value of the BVA metric is 5 x 6, or 30.

The count of the number of cases for the BVA metric will be different in programming languages that support strong typing and run-time checking. For example, a definition of a stack in Ada might look like

```
record STACK is
ITEM: array(1 .. MAXSTACK) of integer;
TOP: integer range 0 .. MAXSTACK;
end STACK;
```

There are still two fields in this structured data type that must be considered by any function that uses a parameter of this stack data type. The second field, TOP, has a finite range and has several obvious values to select for black-box testing. The four cases that we use are 0, 1, MAXSTACK - 1, and MAXSTACK. This implementation of a stack in Ada has a BVA metric value of 4 x 4, or 16.

Note that neither count makes use of the typical way in which a stack is used (access to the stack is usually limited to the top element of the stack, which should be done only
