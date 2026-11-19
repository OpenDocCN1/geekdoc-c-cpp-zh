
```
assertEquals(20, list(0))
assertEquals(10, list(1))
}
```

```
@Test def appendTwoB {
  list.insert(0,10)
  list.insert(1,20)
  assertEquals(20, list(0))
  assertEquals(10, list(1))
}
```

```
@Test def appendTwoUpdate {
  list.insert(0,10)
  list.insert(0,20)
  list(0)+=8
  list(1)+=8
  assertEquals(5, list(0))
  assertEquals(8, list(1))
}
```

```
@Test def appendRemove {
  list.insert(0,5)
  list.insert(1,10)
  list.insert(2,15)
  list.insert(3,20)
  assertEquals(5, list(0))
  assertEquals(10, list(1))
  assertEquals(15, list(2))
  assertEquals(20, list(3))
  list.remove(2)
  assertEquals(5, list(0))
  assertEquals(10, list(1))
  assertEquals(20, list(2))
  list.remove(0)
  assertEquals(10, list(0))
  assertEquals(20, list(1))
}
```

As you should be coming to expect in this text, the tests shown here are not really sufficient to give us confidence in the code. One test that has been left out which is of particular significance for collections like this is a test that adds to the list, empties it completely using remove, then begins adding again. Such boundary cases are particularly common sources of errors in collections.

## 25.4.1 Implementing mutable.Buffer

The previous example of a linked list was extremely minimal and lacked a lot of the functionality that really needed to make a collection useful. One way for us to access significantly more functionality without all that much additional effort is to build on top of the foundation provided by the collection packages in the Scala libraries. For a mutable linked list, the obvious choice for a foundation type is the mutable.Buffer type.

If you look in the Application Programming Interface (API) you will find that mutable.Buffer lists the following nine methods as being abstract.

```
def +=(elem: A): Buffer.this.type
def +=:(elem: A): Buffer.this.type
def apply(n: Int): A
def clear(): Unit
def insertAll(n: Int, elems: Traversable[A]): Unit
def iterator: Iterator[A]
def length: Int
def remove(n: Int): A
def update(n: Int, newelem: A): Unit
```

This means that if we want to extend the mutable.Buffer type we must implement these nine methods. The reward for doing this is that the large number of other methods that are part of mutable.Buffer will automatically work for us. This happens because those other methods are implemented in terms of those nine abstract methods. So for the cost of nine you get many, many others.

The following code shows an implementation of just such a class. This implementation keeps track of both a head and a tail for the list. They are called hd and tl so that they do not conflict with the head and tail members that are part of the general Scala sequence. The class also keeps track of an Int named num so that calls to length and bounds checking can both be done efficiently.

```
package scalabook.adt

import collection.mutable

class MutableSList[A] extends mutable.Buffer[A] {
  private var hd:Node = null
  private var tl:Node = null
  private var num = 0

  private class Node(var data:A,var next:Node)

def +=(elem: A) = {
  if(tl==null) {
    tl = new Node(elem,null)
    hd = tl
  } else {
    tl.next = new Node(elem,null)
    tl = tl.next
  }
  num += 1
  this
}

def +=:(elem: A) = {
  hd = new Node(elem,hd)
  if (tl == null) {
    tl = hd
  }
  num += 1
  this
}

def apply(n: Int): A = {
  if(n < 0 || n>=num) throw new IndexOutOfBoundsException(n+" of "+num)
  var rover = hd
  for(i <- 0 until n) rover = rover.next
  rover.data
}
```

```
def clear() {
hd = null
tl = null
num = 0
}
```

```
def insertAll(n: Int, elems: Traversable[A]) {
if(n<0 || n>num+1) throw new IndexOutOfBoundsException(n+" of "+num)
if(elems.nonEmpty) {
val first = new Node(elems.head,null)
var last = first
num += 1
for(e <- elems.tail) {
last.next = new Node(e,null)
last = last.next
num += 1
}
if(n==0) {
last.next = hd
hd = first
if(tl==null) tl=last
} else {
rover = hd
for(i <- 1 until n) rover = rover.next
last.next = rover.next
rover.next = first
if(last.next==null) tl = last
}
}
}
```

```
def iterator = new Iterator[A] {
var rover = hd
def hasNext = rover!=null
def next:A = {
val ret = rover.data
rover = rover.next
ret
}
}
```

```
def length : Int = num
```

```
def remove(n: Int): A = {
if(n<0 || n>=num) throw new IndexOutOfBoundsException(n+" of "+num)
num -= 1
if(n==0) {
val ret = hd.data
hd = hd.next
if(hd==null) tl = null
ret
} else {
  var rover = hd
  for(i <- 1 until n) rover = rover.next
  var ret = rover.next.data
  rover.next = rover.next.next
  if(rover.next==null) tl = rover
  ret
}
}
```

```
def update(n: Int, newelem: A) {
  if(n<0 || n>=num) throw new IndexOutOfBoundsException(n+" of "+num)
  var rover = hd
  for(i <- 0 until n) rover = rover.next
  rover.data = newelem
}
```

```
override def toString = mkString("MutableSList(", "", ")")
```

Comments on public methods have been omitted as they would mirror those from the main API.

As with the previous list, `insert` and `remove` have special cases in them for handling the end cases. These are situations where either the head or the tail of the list are modified. There is more special case code here, because a reference to the tail is included. The primary motivation for including this reference is that the `++` method for appending to the list is O(1) when we have a tail and we should expect this to be called fairly regularly.

## 25.4.2 Iterators

This code also includes an implementation for the `iterator` method. This method is supposed to give us back an `Iterator` that can be used to run through the list efficiently. Using a loop with an index and `apply` to go through a linked list is not efficient. To be more specific, running through a linked list in that way requires O(n^2) operations. This is because `apply` runs through the entire list up to the requested index. So the first request has to take 0 steps, but the next takes 1 and the third takes 2. This continues up to the last call which has to run through n - 1 links. The sum of these is n(n - 1)/2 which is O(n^2). Using an `Iterator` provides a way for any outside code to walk through the elements of the list in O(n) operations. As we have seen before, an `Iterator` has methods called `next` and `hasNext` that let us walk through the elements. These are the only things we have to write to create our own `Iterator`. In the implementation of our list, they look much like the code we use for the loops that are internal to the class. We have a `rover` that begins at the head. The `hasNext` method simply checks if `rover` has gotten to the `null` at the end of the list. The `next` method moves `rover` to be `rover.next` and returns the data `rover` had been referencing.

### Fitting the Scala Collection Libraries

If you play a bit in the REPL with the code that is shown here for the mutable singly-linked list, you will find that while it works correctly, there are a few behaviors that are less than ideal. In particular, if you call methods like `map` or `filter`, the resulting collection will be an **ArrayBuffer**. This is not the behavior you have come to expect from Scala collections where these methods tend to return the same type they operate on. This happens because we did not write those methods and we are relying on the implementations in the **Buffer** supertype to provide them. The **Buffer** type defaults to giving back an **ArrayBuffer** so that is what we see here.

If the solution to this required rewriting all of the methods that return collections, it would greatly reduce the benefit of extending the **Buffer** trait. The Scala collections library has been designed so that this is not required, but getting these methods to return a different type is still a bit challenging. To make your collection really fit in with the main collections library, there are a few things that need to be done. Instead of just extending the **Buffer** type, we also extend the **BufferLike** type. The **BufferLike** trait is one of a number of traits that end in **Like** that can be used to add onto the libraries.

The **BufferLike** trait takes two parameters. One is the type of the collection and the other is the collection type. In this case, **MutableSList**[A]. That second type of parameter tells it what should be returned for calls that create a new collection, such as **filter** and **map**. Beyond this, things get a bit more complex. We need to specify a way for these types to be built. For our code, this leads to inheriting from **GenericTraversableTemplate**, making a companion object that is a **SeqFactory**, and making our class inherit from **Builder** as well. Putting it all together, the changes look like this.

```
import collection.generic._

class MutableSList[A] extends mutable.Buffer[A]
  with GenericTraversableTemplate[A,MutableSList]
  with mutable.BufferLike[A,MutableSList[A]]

...

override def companion: GenericCompanion[MutableSList] = MutableSList

def result() = this

...
}

object MutableSList extends SeqFactory[MutableSList] {
  implicit def canBuildFrom[A] : CanBuildFrom[MutableSList[_], A,
    MutableSList[A]] =
    new GenericCanBuildFrom[A]

  def newBuilder[A]: mutable.Builder[A, MutableSList[A]] =
    new MutableSList[A]
}
```

This begins to pull in aspects of the Scala language that are mainly important for library writers. As the goal of this book is not to turn you into a proficient Scala library writer, we will not be putting this type of functionality into future collections as it obfuscates the concepts that you should be learning.
