# Chapter 29

# Trees

+   29.1 General Trees .................................................... 735
+   29.1.1 Implementations ............................................ 736
+   29.1.2 Traversals ....................................................... 737
+   29.2 Project Integration: Formula Parsing .................... 740
+   29.2.1 Formula Tree Traversals and In-order Traversal .... 744
+   29.3 Binary Search Trees: Binary Trees as Maps ............ 745
+   29.3.1 Order Analysis ................................................. 751
+   29.3.2 Immutable BSTs ............................................... 752
+   29.4 End of Chapter Material ........................................ 755
+   29.4.1 Summary of Concepts ...................................... 755
+   29.4.2 Exercises ......................................................... 756
+   29.4.3 Projects ........................................................... 757

> "I think that I shall never see
> A poem as lovely as a tree." -- Joyce Kilmer

In this chapter you will learn about the concept of a tree as they are known in Computer Science. While we will not be writing poems about them, we will construct some lovely code to provide efficient implementations of some Abstract Data Type (ADT).

# 29.1 General Trees

Chapter 25 introduced the concept of the linked structure using the simplest form of a linked list. The most general expression of a linked structure is the graph that was briefly presented in chapter 28. A tree is a linked structure that falls somewhere between these two extremes. Like the other two, a tree is formed of nodes with edges between them. We consider these edges to have a direction, pointing from one node to another. Unlike a graph, where we can do pretty much anything we want with with the edges between the nodes, to qualify as a tree, there are certain limitations. We will run through these and introduce the basic terminology, which is largely a mixture of metaphors from biology and genealogy.

A tree can include any number of nodes. One node is the root of the tree. Consider that you have a node C and another node P such that there is an edge from P to C. See figure 29.1 for an example. We call P the PARENT of C and C is the CHILD of P. To qualify as a tree, every node has one incoming edge except the root, which has zero. As a result, there is one and only one path from the root to any given node. Other nodes that have an edge going from P to them are the SIBLINGS of C. Going further with the genealogy metaphor, the nodes can can be reached going down edges from a node are called the DESCENDANTS of that node. Similarly, the nodes that are on the path from a node to the root, including the root, are the ANCESTORS of the node.