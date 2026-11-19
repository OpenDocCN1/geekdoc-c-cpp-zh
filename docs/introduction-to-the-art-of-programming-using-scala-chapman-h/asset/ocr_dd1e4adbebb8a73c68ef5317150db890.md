of the simplicity of the stack ADT. No loops or complex logic is required because all access, both adding and removing, happens at the top.

Test code for this class is identical to that for ArrayStack with the word Array changed to List. Only one of those substitutions is functional instead of cosmetic, the instantiation of the stack in the `BSE` method.

# 25.7.2 Linked List-Based Queue

The same procedure can be used to create a queue that uses a linked list for the data storage. For the stack we only needed to keep one end of the list that we could add to and remove from. In the case of a queue, we need to keep track of both ends of the list. One of them will be the front and the other will be the back. Which is the head and which is the tail is determined by the functionality that we need. New elements should be added at the back and removed at the front. We just saw that the head can do both of these operations efficiently. What about the tail?

In the case of a singly-linked list, we can only add efficiently at the tail, we can not easily remove from there. This goes back to that problem that in order to remove from a singly-linked list, you need to know the node in front of the one you are removing and we can not walk backwards up the list. For this reason, the back of the queue must be the tail of the list if we want to maintain O(1) performance.

Code for a list-based queue is shown here. There are a few more special cases that have to be dealt with which make this code longer than that for the stack. In particular, there are adjustments to the back that are required when an element is added to an empty queue or a remove takes out the last element from the queue.

```
package scalabook.adt

class ListQueue[A] extends Queue[A] {
  private class Node(val data:A, var next:Node)
  private var front:Node = null
  private var back:Node = null

  def enqueue(obj:A) {
    if(front==null) {
      front = new Node(obj,null)
      back = front
    } else {
      back.next = new Node(obj,null)
      back = back.next
    }
  }

  def dequeue():A = {
    assert(!isEmpty,"Dequeue called on an empty queue.")
    val ret = front.data
    front = front.next
    if(front==null) back = null
    ret
  }

  def peek:A = front.data

  def isEmpty:Boolean = front==null
```