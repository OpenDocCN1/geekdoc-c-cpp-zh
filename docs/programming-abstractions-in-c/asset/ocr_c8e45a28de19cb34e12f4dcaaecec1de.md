![](bbox=[0.33, 0.125, 0.54, 0.225])

Show the state of the partially ordered tree after inserting a node with the key 1521.

# 26. What is the relationship between heaps and partially ordered trees?

# Exercises

+   1. Using the low-level, structure-based version of the `graph.h` interface, design and implement a function

```
void readGraph(SimpleGraph & g, istream & infile);
```

that reads a text description of a graph from `infile` into the graph `g` passed by the client. The input stream, which must already be open, consists of lines that can be in any of these three forms:

+   - `x` Defines a node with name `x`
+   - `x - y` Defines the bidirectional arc `x <-> y`
+   - `x -> y` Defines the directional arc `x -> y`

The names `x` and `y` are arbitrary strings that do not contain a hyphen. Either of the two connection formats should also allow the user to specify the cost of the arc by enclosing a number in parentheses at the end of the line. If no parenthesized value appears, the cost of the arc should be initialized to 1. The definition of the graph ends with a blank line or the end of the file.

New nodes are defined whenever a new name appears in the data file. Thus, if every node is connected to some other node, it is sufficient to include only the arcs in the data file because defining an arc automatically defines the nodes at its endpoints. If you need to represent a graph containing isolated nodes, you must specify the names of those nodes on separate lines somewhere in the data file.

When reading in an arc description, your implementation should discard leading and trailing spaces from the node names, but retain any internal spaces. The line

```
San Francisco - Denver (954)
```