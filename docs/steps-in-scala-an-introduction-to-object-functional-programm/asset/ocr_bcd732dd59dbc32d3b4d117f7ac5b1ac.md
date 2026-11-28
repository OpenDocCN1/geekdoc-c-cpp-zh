```
package scalabook.iter

class PreOrderDFST[T](start: T,
    provider: TraversableProvider[T])
    extends ToStringTraversable[T] {
  def foreach(f: T => Unit) = foreach(start, f)

  private def foreach(start: T, f: T => Unit) {
    f(start)
    provider.foreach(start, foreach(_, f))
  }
}
```

Figure 11.11 Implementation of a pre-order, depth-first tree traversal.

Exercise 11.3 Implement a nonrecursive version of the pre-order depth-first traversal.

Exercise 11.4 Implement the post-order depth-first traversal and the breadth-first traversal.

Exercise 11.5 Now that all the details are in place, implement the deep matching feature at the end of Chapter 10 using the new techniques.

# 11.4 Going on further

What are the differences between the two approaches (iteration, traversal)? How different or similar might they be? Are they the only approaches? What are the general concerns when iterating? Regardless of our investigation and findings in the previous sections, we attempt to name a few directions of interest in the following paragraphs.

# User-directed versus collection-directed

Using the iterator is rather user directed. We, the users of the API, drive the whole process. We control when and whether to continue seeing the items, if more of them still exist. On the other hand, we have no control on the iterator itself with a `for`, unless of course we force some kind of an abnormal exit, via throwing an exception.

It should be evident by now that using `hasNext` performs the iteration *externally*, while using `for` performs the iteration *internally*. It is a matter of who is responsible for doing it. Internal iteration is usually called *traversal*.