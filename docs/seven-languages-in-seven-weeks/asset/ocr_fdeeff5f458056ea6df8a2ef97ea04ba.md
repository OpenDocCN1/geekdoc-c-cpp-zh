of cake, but you can't use the + or - to combine sets, as you would in Ruby. In Scala, you want to use ++ and - for set union and set difference:

```
scala> animals + Set("armadillos", "raccoons")
res28: scala.collection.immutable.Set[java.lang.String] =
Set(bears, tigers, armadillos, raccoons, lions)
```

```
scala> animals - Set("lions", "bears")
res29: scala.collection.immutable.Set[java.lang.String] = Set(tigers)
```

You can also perform set intersection (elements in two sets that are the same) with **++**:

```
scala> animals ** Set("armadillos", "raccoons", "lions", "tigers")
res1: scala.collection.immutable.Set[java.lang.String] = Set(lions, tigers)
```

Unlike a List, a Set is independent of order. This rule will mean that equality for sets and lists is different:

```
scala> Set(1, 2, 3) == Set(3, 2, 1)
res36: Boolean = true
```

```
scala> List(1, 2, 3) == List(3, 2, 1)
res37: Boolean = false
```

That's enough set manipulation for now. Let's move on to maps.

# Maps

A Map is a key-value pair, like a Ruby Hash. The syntax should be familiar to you:

```
scala> val ordinals = Map(0 -> "zero", 1 -> "one", 2 -> "two")
ordinals: scala.collection.immutable.Map[Int,java.lang.String] =
Map(0 -> zero, 1 -> one, 2 -> two)
```

```
scala> ordinals(2)
res41: java.lang.String = two
```

Like a Scala list or Set, you specify a Map with the Map keyword. You separate the elements of the map with the -> operator. You just used some syntactic sugar that makes it easy to create a Scala map. Let's use another form of the hash map and specify the types of the key and value:

```
scala> import scala.collection.mutable.HashMap
import scala.collection.mutable.HashMap
```

```
scala> val map = new HashMap[Int, String]
map: scala.collection.mutable.HashMap[Int,String] = Map()
```

2. Use & beginning in Scala 2.8.0, because ** is deprecated.