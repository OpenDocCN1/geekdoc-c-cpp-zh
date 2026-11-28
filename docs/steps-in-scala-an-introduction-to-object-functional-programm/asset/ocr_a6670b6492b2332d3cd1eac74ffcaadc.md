Collection classes mixing in this class provide a method elements, which returns an iterator over all the elements contained in the collection.

It is interesting to note that this pattern is ubiquitous. Microsoft's C# defines IEnumerable, which plays the same role as Iterable:

```
public interface IEnumerable<T> : IEnumerable
```

Exposes the enumerator, which supports a simple iteration over a collection of a specified type.

The idea, in all three languages, is to return an object that we can use to iterate over all the elements of the underlying collection. Also, while an Iterator is normally a one-off utility, an Iterable plays the role of a generator for iterators. So, referring to the Scala version, one can repeatedly call elements and always get a fresh object to work on. The usual programming pattern deals with some tedious code, like the following:

```
scala> val list = List(1, 2, 3, 4, 5)
list: List[Int] = List(1, 2, 3, 4, 5)

scala> val iter = list.elements
iter: Iterator[Int] = non-empty iterator

scala> while(iter.hasNext) println(iter.next);
1
...
5
```

# 11.1.2 Traversables

But we already know that Scala promotes another style of iteration, the one using the for construct:

```
scala> for(i <- list) { println(i); }
...
```

With this approach, we provide the list with a code block to execute for each one of its elements. Note that Java also provides a foreach construct which is syntactically similar to the above but is, in effect, translated by the compiler to equivalent code of the hasNext/next style. In this programming style, the programmer is not responsible for checking whether there are more items in the collection and for