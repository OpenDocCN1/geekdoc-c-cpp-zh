regular or circular configurations. In the regular configuration, the end (first or last element) of the list is represented by a null reference. In the circular configuration this point back to the other end of the list.

The program must always keep track of at least one element of a linked list. For a regular, singly-linked list, this must be the head. All elements of the list are reachable from the head, but because references are one way, if you lose your reference to the head, any nodes that had been in front of the one you keep will be lost. The figure shows another reference at the other end of the list to a tail. Storing the tail is not generally required, but it can make certain operations significantly faster. In particular, adding to the end of a mutable list is O(1) if you do not keep track of the tail, but can be done in O(1) if you do keep track of the tail. For this reason, we will keep track of the tail in our final mutable, singly-linked list despite the fact that it will add a fair bit of complexity to the code.

# 25.4 Mutable Singly-Linked List

The first form of linked list that we will implement is a very basic mutable, singly-linked list. We will include only the four methods that were listed above even though this minimal an implementation is not very useful. It is instructive to start here so that the details of other methods do not get in the way of your understanding.

The class below shows what such a linked list might look like. The get and set methods have been changed to apply and update to take advantage of the Scala syntax rules for these special methods, but the logic inside of them has not changed.

```
```scala
package scalabook.adt

/**
 * This is a very simple implementation of a basic linked list.
 * @tparam A the type stored in the list.
 */
class SinglyLinkedList[A] {
  private class Node(var data:A, var next:Node)
  private var head:Node = null

/**
 * These methods gets the value at a specified index. If the index is beyond the
 * length of the list a NullPointerException will be thrown.
 * @param index the index to get.
 * @return the value at that index.
 */
def apply(index:Int) : A = {
  assert(index>=0)
  var rover = head
  for(i <- 0 until index) rover = rover.next
  rover.data
}

/**
 * Sets the value at a particular index in the list. If the index is beyond the
 * length of the list a NullPointerException will be thrown.
 * @param index the index to set the value at.
```
```