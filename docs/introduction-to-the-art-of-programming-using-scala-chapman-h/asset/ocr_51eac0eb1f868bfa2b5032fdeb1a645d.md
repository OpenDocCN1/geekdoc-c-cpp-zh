These are the same values that were used in the previous example, only now they are sorted. It should be clear that doing this produces a tree with 0 and the root and the other values running down the right. This is a tree that has the structure of a singly-linked list and the operations on it have the same performance as a singly-linked list. That is to say, the three main operations are all O(n) for this tree.

The structure of a tree is often described as being balanced or unbalanced based on how similar the heights of left and right subtrees are. The original example tree shown in figure 29.5 is balanced. There is no configuration of nodes for those key values that has a lower total height and if you pick and node in the tree, the difference in height between the left and right subtrees is never more than one. On the other hand, the tree you get if those same key values are added in sorted order is completely unbalanced.

A balanced BST has O(log(n)) performance for searching, insertion, and removal. This is a result of the fact that all of these operations run from the root down a single path through the tree. In a balanced tree, the number of nodes at a depth, d, scales as O(2^d) so the total number depth for n nodes goes as O(log_2(n)). This should not be surprising given the similarity to the binary search that was discussed earlier.

So an ideal tree gives O(log(n)) behavior while the worst possible tree configuration is O(n). These are called the BEST-CASE and WORST-CASE orders. Often we care more about the AVERAGE-CASE behavior of a system. If keys are added to a BST in random order, the resulting tree is fairly well balanced giving an average-case behavior of O(log(n)). The average case has a higher coefficient than the best case, but it is still the same order. Unfortunately, the scenarios that produce worst-case performance in a BST are not all that uncommon. We have already seen that sorted, or nearly sorted data will lead to worst-case behavior. It is also possible to start with a fairly well-balanced tree and have it become unbalanced. For example, if the usage of a BST is such that old nodes are removed and new ones added, but new ones tend to be above or below the average of the old ones, the tree might start off balanced, but it will skew over time. A possible solution to this is described in chapter 35.

This discussion should make it clear why the file ends with a companion object that has an apply method to build a tree using a recursive descent of the sorted data. This insures that the tree that is produced is perfectly balanced. Of course, this comes with the overhead of having to sort the sequence and convert it to an indexed sequence. That conversion is needed to prevent the random access in the binaryAdd method from producing O(n^3) behavior.

# 29.3.2 Immutable BSTs

Now you have seen how a BST can be used to implement a mutable map, what about an immutable one? To do this, one can use an approach very similar to what was done for the immutable singly-linked list. The type for the immutable map itself is abstract with redefinitions of methods that are required to make it so that the return a more specific type. There are subtypes for a node as well as for an empty tree. The latter is the equivalent of Nil for the List type. Here is a possible implementation of this type.

```
package scalabook.adt

abstract sealed class ImmutableTreeMap[K <% Ordered[K],+V] extends Map[K,V] {
 def [B >: V](kv:(K,B)):ImmutableTreeMap[K,B]
 def -(K:K):ImmutableTreeMap[K,V]
}

private class Node[K <% Ordered[K],+V](private val key:K,
```