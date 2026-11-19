compiles to these getter and setter methods and the `throw` expression has the type `Nothing`, which is a subtype of every other type in Scala.
The choice between these approaches is mostly one of style, but it is possible that
the use of inheritance here could produce slightly slower code when it is compiled.
Inherited methods use virtual function calls, which have more overhead than calling
a `final` method that nothing overrides. Whether the compiler produces code that is
slower in this case depends on the compiler. Testing this on your own platform is left
as an exercise for the reader.

# 25.6 Immutable Singly-Linked List

The two linked list implementations we looked at earlier were both for mutable linked
lists. So we could instantiate a list and then modify the contents in various ways. This
worked well with the `Buffer` trait, but it turns out that the first linked list we worked with
in Scala was the `List` class, which represents an immutable linked list.

Immutable linked lists only make sense as singly-linked lists because you are not allowed
to change data or links. Once a list is created, it must remain completely intact and un-
changed. Adding to the front of the list, an operation that we have done with `::`, appends
a new node without altering the ones before it in any way. Unlike the mutable lists,
where the list wraps around the nodes and hides them from view, in an immutable linked
list, the nodes are the list. There is nothing wrapped around them.

The code below gives an implementation of an immutable, singly-linked list. This uses
a design similar to that for the `List` class itself. Instead of being a single class, it is a
small hierarchy with the primary class we normally use to refer to the list being abstract and two
subtypes to represent empty and non-empty nodes.

```
package scalabook.adt

import collection.immutable.LinearSeq

sealed abstract class ImmutableSList[+A] extends LinearSeq[A] {
  def ::[B >: A](elem:B):ImmutableSList[B] = new Cons(elem,this)
  override def iterator = new Iterator[A] {
    var rover:LinearSeq[A] = ImmutableSList.this
    def hasNext = !rover.isEmpty
    def next = {
      val ret = rover.head
      rover = rover.tail
      ret
    }
  }
}

final class Cons[A](hd:A,tl:ImmutableSList[A]) extends ImmutableSList[A] {
  def length = 1+tl.length
  def apply(index:Int):A = if(index==0) hd else tl.apply(index-1)
  override def isEmpty = false
  override def head = hd
```