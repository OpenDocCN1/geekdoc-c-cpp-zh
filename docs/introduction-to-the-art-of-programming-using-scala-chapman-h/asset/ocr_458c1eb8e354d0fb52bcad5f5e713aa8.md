```
List(6, 9, 1)
List(3, 9, 1)
```

+   • grouped(size:Int) – Runs through the sequence, grouping items into groups of the specified size.

```
scala> lst.grouped(2).foreach(println)
List(7, 4)
List(6, 3)
List(9, 1)
```

```
scala> lst.grouped(3).foreach(println)
List(7, 4, 6)
List(3, 9, 1)
```

+   • inits – Provides an iterator going from the full sequence to an empty one, removing elements from the end.

```
scala> lst.inits.foreach(println)
List(7, 4, 6, 3, 9, 1)
List(7, 4, 6, 3, 9)
List(7, 4, 6, 3)
List(7, 4, 6)
List(7, 4)
List(7)
List()
```

+   • permutations – Lets you run through all the permutations of the sequence. Note that the example here only does permutations of the first three elements as there are 6! = 720 different ones for the full list.

```
scala> lst.take(3).permutations.foreach(println)
List(7, 4, 6)
List(7, 6, 4)
List(4, 7, 6)
List(4, 6, 7)
List(6, 7, 4)
List(6, 4, 7)
```

+   • sliding(size:Int) – Provides an iterator that gives the effect of sliding a window of a certain size across the sequence.

```
scala> lst.sliding(2).foreach(println)
List(7, 4)
List(4, 6)
List(6, 3)
List(3, 9)
List(9, 1)
```

```
scala> lst.sliding(3).foreach(println)
List(7, 4, 6)
List(4, 6, 3)
List(6, 3, 9)
List(3, 9, 1)
```