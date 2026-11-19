and it allows us to throw out half the data. So we go to the right child. We are not looking for index 6 on the right child though. Instead, we are looking for index 1. The left child was the first 4 and the root itself was another. So we have thrown out the first 5 elements and we subtract that from the index we are looking for.

So after one comparison we are on the subtree with 'z' at the top looking for index 1. The size of the left child is 2. This is larger than the index we are looking for, so we go to the left. When we move to the left, the index stays the same because we are not jumping past any elements. After two comparisons we are on 'c' looking for index 1. The left child of 'c' is empty and therefore has a size of zero. That is smaller than the index we are looking for so we go to the right and subtract 1 from the index we are looking for because we skipped the node with 'c'. We are now on node with 'q' looking for index 0. The left child of 'q' is empty, giving it size zero, the same as the index we are looking for, and therefore 'q' is the value we are looking for.

This process illustrates how storing the size only can let us find values at indexes in a number of operations proportional to the height of the tree. That is slower than for an array, but significantly faster than what a linked-list would provide.

What would happen if we looked at index 6 again after adding the 't'? Again, we start at 'h' and see the left child has size 4. Then we move to 'z' on the right looking for index 1. The left child of 'c' has size 3 so we move to the left, still looking for index 1. The left child of 'c' has a size of 1 meaning that 'c' is the node we are looking for.

This same type of searching could be done with an index annotation. However, an index annotation can not be maintained efficiently. To see this, look closely at the differences between the numbers annotating the nodes in figure 35.3. The size values only changed for the nodes with 'c', 'z', and 'h'. That is the path from the new node up to the root, a path that will have length O(log(n)) in a balanced tree. The index annotation has changed for 'c', 'q', 'z', and 'p'. The is everything after the inserted value. In this case the difference is 3 to 4, but you can picture putting the new value at index 1 to see that the number of indexes that need to change scales as O(n). This tells us that we want to augment our nodes with size, not index values.

The code below is an implementation of an order-statistic tree that extends the mutable.Buffer trait. This class uses internal classes for Node and INode as well as an internal object declaration for Empty. While this mirrors some of the style of the immutable tree in the last section, this tree is mutable and everything in INode is a var. While this uses a similar class structure to the immutable AVL tree, it has a very different implementation with more overloaded methods and a lot fewer uses of match.

The code for the Buffer methods themselves are generally short, as are the methods in Empty. The majority of the code is in INode, specifically in the methods for removing and rotating. The use of Empty with methods for +, +:, and insert keep the insertion code short. The recurring theme we see in this code is comparing an index to the size of the left child.

```
package scalabook.adt

import collection.mutable

class OrderStatTreeBuffer[A] extends mutable.Buffer[A] {
  abstract private class Node {
    def size:Int
    def height:Int
    def +(elem:A):Node
    def +:(elem:A):Node
    def apply(n:Int):A
```