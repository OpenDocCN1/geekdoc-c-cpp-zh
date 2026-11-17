Allocations on the large object heap can impact performance in the following ways:

+   • **The cost of large object allocation**: With the common language runtime making the guarantee that the memory for every new object it gives out is cleared, the allocation cost of a large object is dominated by memory clearing.

+   • **The cost of large object collection**: The large object heap and Gen 2 are collected, so if one's threshold is exceeded, a Generation 2 collection is triggered. If a Gen 2 collection is triggered because of the large object heap, Gen 2 might not be much smaller after the garbage collection. If there is not much data on Gen 2, this has minimal impact, but if it is large, it causes performance problems when many Gen 2 collections are triggered.

An example is as follows:

```
class BinaryTree
{
    Data dat;
    BinaryTree left;
    BinaryTree right;
};
BinaryTree[] btTree = new BinaryTree[nodes];
```

If the object nodes are large, the garbage collector will need to go through at least two references per element. Another approach would be to store the index of the right and the left nodes:

```
class BinaryTree
{
    Data dat;
    uint left_index;
    uint right_index;
};
```

# Conclusion

In this chapter, we learned about how memory heaps are used in applications. We explored the various types of heaps—large object heap, small object heap, and the generations of the garbage collector.