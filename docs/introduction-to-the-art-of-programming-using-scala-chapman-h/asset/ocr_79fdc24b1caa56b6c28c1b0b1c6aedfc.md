![](bbox=[0.42, 0.08, 0.58, 0.5])

FIGURE 24.2: This figure shows a graphical representation of an array-based stack and how it changes over several operations. The stack stores data in the array and uses an integer index to keep track of the position of the top.

This trait effectively defines the ADT in Scala. Once we have it, we can work on a class that extends the trait and provides concrete implementations of the methods. Before we show the code for such an implementation, we should pause to think about how it might work and what it would look like in memory. A possible view of this is shown in figure 24.2. For illustration purposes, this stack stores Ints. We have an array that stores the various values as well as an integer value called top that stores the index where the next element should be placed in the stack. Each time a value is pushed, it is placed in the proper location and top is incremented. When a value is popped, top is decremented and the value at that location is returned.

Though this figure does not show it, we also need to handle the situation where enough elements have been pushed that the array fills. In this situation, a larger array needs to be allocated and the values should be copied over so that we have room for more elements.

Code that implements this view of a stack can be seen here.

```
package scalabook.adt

class ArrayStack[A : Manifest] extends Stack[A]{
  private var top = 0
  private var data = new Array[A](10)
```