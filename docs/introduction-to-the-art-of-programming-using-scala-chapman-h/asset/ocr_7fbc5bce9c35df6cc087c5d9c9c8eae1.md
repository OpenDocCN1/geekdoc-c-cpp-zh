```
```scala
scala> res0
res9: scala.collection.immutable.Set[Int] = Set(1, 2, 3)
```
```

All of the operations that were done have not altered it in any way.

As we saw earlier, there is another Set type in the scala.collection.mutable package. You could get to this type using the fully specified name of scala.collection.mutable.Set. However, doing so not only requires a lot of typing, it also makes code difficult to read. You could import scala.collection.mutable.Set and then refer to it as just Set. The problem with this approach is that you can no longer easily refer to the immutable Set type. A recommended style for dealing with this is to import scala.collection.mutable. The packages in Scala are truly nested. As a result, this import will allow us to refer to a mutable set by the name mutable.Set and the immutable set as just Set.

All the operations that you can do with an immutable set are available on a mutable set as well. Above we used the + operator on the immutable set and it works equally well on the mutable set.

```
```scala
scala> import scala.collection.mutable
import scala.collection.mutable
```
```

```
```scala
scala> val mset=mutable.Set(1,2,3)
mset: scala.collection.mutable.Set[Int] = Set(1, 2, 3)
```
```

```
```scala
scala> mset + 4
res10: scala.collection.mutable.Set[Int] = Set(1, 4, 2, 3)
```
```

```
```scala
scala> mset
res11: scala.collection.mutable.Set[Int] = Set(1, 2, 3)
```
```

This code shows you the import statement, the declaration of a mutable set after the import, and the creation of a new set by adding an element to the old one. Just using + does not change the mutable set. The way in which the mutable set differs from the immutable version is that it includes additional operators and methods.

To see this we will call one of those extra operators. On a mutable set we can use += the same way we might with an Int that was declared as a var.

```
```scala
scala> mset += 4
res12: mset.type = Set(1, 4, 2, 3)
```
```

```
```scala
scala> mset
res13: scala.collection.mutable.Set[Int] = Set(1, 4, 2, 3)
```
```

You can see from this that the use of += actually changes the original set. The += does not exist on the immutable set type. If you try to call it, you will get a syntax error. The list of methods/operators on the mutable set that mutate them includes the following for Set[A].

+   - `+= (elem : A) - Adds the specified element to the set.
+   - `-= (elem : A) - Removes the specified element from the set. Does nothing if it was not there initially.
+   - `++=(xs : TraversableOnce[A]) - Adds all the elements from a collection into the set. The TraversableOnce type is the most basic type for Scala collections so this can be used with any of the collections in Scala. Traversable inherits from TraversableOnce.