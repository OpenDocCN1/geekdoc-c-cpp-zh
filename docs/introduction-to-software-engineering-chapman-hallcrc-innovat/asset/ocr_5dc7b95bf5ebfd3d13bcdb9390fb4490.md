# 5.6 SOME CODING METRICS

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
while (found ! = 0)
{
...
}
```

leaves the McCabe cyclomatic complexity unchanged.

Each of these program fragments has a graph similar to the one shown in Figure 5.8. Each of these graphs has three relevant vertices (nodes), corresponding to the three identified lines in the program. There are also three edges in each graph. Therefore, both of these two loops have a McCabe cyclomatic complexity of 3 - 3 + 2, or 2. Adding nonbranching statements between the braces adds 1 to both the count of vertices and the count of edges, leaving the value of this metric unchanged. Note that changing a while-loop to an equivalent do-while-loop also leaves this metric invariant.