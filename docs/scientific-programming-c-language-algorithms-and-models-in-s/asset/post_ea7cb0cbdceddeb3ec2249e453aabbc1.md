
to the fact that the function buildHeap does not perform any operations on the elements without children. So, it is enough to start working on the highest index element having at least one child. This element is the parent of the last element, and thus has index equal to (int) (N)/2.

### Hands on 16.4 - Two ways to build a heap

![](img/570d1241c963f2cc16893c13be889b10_513_0.png)

Write two programs reading a vector with N data items in input and ordering it into a heap. The first program should implement the algorithm described in Section 16.2.2, while the second one exploits the one we just showed. Compare their performances when varying the length N in case the input vector contains a random sequence of data and in case it contains a sorted sequence in increasing or decreasing order. Before performing the “experimental” measurements, i.e., executing the programs, can you predict, at least at a qualitative level, how the computation time increases in the six considered cases (the two programs with three types of input)?

### 16.2.4 Sorting with a heap: Heapsort

Once you have understood the rules for building and managing a heap data structure, it should not be hard to imagine an efficient algorithm to sort a data set by means of a heap.

### Exercise 16.2 - Sorting a heap

![](img/570d1241c963f2cc16893c13be889b10_513_1.png)

Before continuing to read, try to imagine an algorithm that can sort a data set using only a heap data structure. Basically use the functions given in Section 16.2.3. Try to estimate the execution time of this algorithm in the typical, best and worst case scenario.

The algorithm we explain in the following most probably corresponds to the one you have imagined as an answer to the Exercise 16.2. The algorithm Heapsort efficiently sorts a data set by simply performing the following two operations (we are sorting the data in an increasing order):

- insert the data to be sorted in a heap, giving the elements with smaller values a higher priority;
- one by one extract the elements from the heap, restoring a correct heap after each extraction.

Thanks to the priority we choose, the first element which is extracted from the heap and returned by the Heapsort algorithm is precisely the smallest one. At each step of the algorithm the smallest element among the remaining ones is returned. In this way, the Heapsort algorithm returns the input data in increasing order.

For the Heapsort algorithm to return the data sorted in increasing order in the same vector used to communicate the data in input (as is the case, for example, for the function quicksort in Section 15.3.2), we slightly need to change the above algorithm. Namely, the data are sorted in a heap, but giving a higher priority to those with larger value. When removing the elements from the heap, we should imagine the data vector consists of two parts. A first part containing the heap, diminishes by one element at each removal operation. The second part contains the sorted data in increasing order. So, each time an element is removed from the root of the heap, it is placed in the second part of the vector. Consider a vector of length N. When k elements have been extracted from the heap, the first N - k vector elements contain the remaining heap. The extracted elements (the k highest ones) occupy the other k vector locations in the proper order such that the highest element occupies location N. During the next extraction, we want to place the highest element of the heap, contained in the root, in the vector position N - k. So, we just need to swap the elements with the indices 1 and N - k. This swap also performs the first operation required to reestablish a correct heap after the extraction (Section 16.2.3), namely moving the last element of the heap into its root.

### Hands on 16.5 - Heapsort

![](img/570d1241c963f2cc16893c13be889b10_514_0.png)

Write a program using the Heapsort algorithm to sort the data read from a file. Measure the performance of this algorithm by varying the number N of the data to be sorted. Also consider those data sequences which are difficult to sort with the Quicksort algorithm (without doing the initial random permutation).

## 16.3 Elementary search methods

In this chapter we have analyzed data structures on which we can efficiently perform operations, such as inserting and removing an element. Still, these structures are not adequate to search for one specific member. We now have a look at how to make this operation efficient, i.e., such that it takes at most O(log N) elementary operations for a data set consisting of N items.

### 16.3.1 Binary search trees

In Section 5.2.2 we show how the binary search algorithm works. Although the binary search on already sorted data is efficient, it is not such an interesting case, because in practice the actual problem is precisely how to get hold of a sorted structure. Usually, the problem consists in maintaining a dynamic data set in a sufficiently ordered structure, such that elements can be efficiently added, searched and removed.

There exist many data structures allowing to store data such that searching an element is an efficient operation. The majority of these structures have a tree-like topology. As we already partially discovered in Chapter 13 and from what we will see here, the cost of managing a tree-like data structure is at most proportional to its maximum depth. This is why the algorithms that have been invented during the last 50 years mainly aim at maintaining a tree as balanced as possible with the least number of operations. To keep our discussion short and concise, we just focus on the simplest structure, the binary tree. We refer the reader to more complete textbooks [Cormen et al. (1990)] for the treatment of more complicated algorithms, such as red-black trees or Fibonacci heaps.

In a binary tree, such as the one in Figure 16.11, each node has (apart from the data item it contains) three pointers: the first one points to the parent node, and the other two to the child nodes, if they exist. By convention, we assign the value NULL to the pointers pointing to nodes which are not yet present in the tree (for example, the pointer to the parent node of the root and those to the child nodes of the leaves). Considering the fact that the node at the root can change when the tree is updated, it is convenient to keep a variable root pointing to the node serving as root.

![](img/570d1241c963f2cc16893c13be889b10_516_0.png)

Fig. 16.11 An example of a binary tree. Each node contains the data item to be stored and three pointers defining its family ties. The data have been inserted in the nodes such as to satisfy the fundamental property of a binary search tree.

The structure of the node could be as follows:

```
struct node {
    data_type datum;
    struct node *up, *left, *right;
};
```

where datum is a data item stored in the node. up points to the parent node, while left and right to the two child nodes. As usual, we prefer to define a new type myNode with the command

```
typedef struct node myNode;
```

to keep the program more concise.

The nodes of a heap structure have a well-defined position in the vector of elements, and therefore also in the physical computer memory. The family ties in a heap are determined entirely by their position in the vector. Instead, in a generic binary tree, the order in which the nodes are written in the memory is irrelevant. Their family ties are made explicit by means of the pointers of each node (analogous to what occurs in linked lists, shown in Figure 16.4). For example, if we want to reserve memory for new nodes, the allocation in memory does not necessary have to be contiguous to the already used one. Nevertheless, it is important to realize that, once a node has been saved in a certain memory location, it cannot be moved, simply because the pointers to that node are using this memory location address. Therefore, we strongly advice to not use the command to dynamically re-allocate memory (realloc) when the data structure is based on the use of pointers.
