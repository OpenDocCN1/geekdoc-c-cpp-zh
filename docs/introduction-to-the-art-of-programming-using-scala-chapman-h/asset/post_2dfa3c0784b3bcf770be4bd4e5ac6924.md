
map(_.filter(_.isLetter).toLowerCase).toSet
source.close()
words
}

A function is defined using the signature that was described. This function includes only four statements. The first and third statements in the function open the file and close it. The last statement is just an expression for the set that was created from the source. The second statement is where all the work is done and is worth looking at in detail.

This line declares the variable words and makes it equal to a set of the words. To do that it gets the lines from the source and turns them into a sequence. The `toSeq` call makes types work out better with `flatMap`. As you might recall, `getLines` returns an `Iterator`. The `Iterator` type is a collection that you can only pass through once. It is consumed during that pass. By bumping it up to a sequence we get something that works better with the `Array[String]` that we get from the split method.

After the lines are converted to a sequence there is a call to `flatMap`. This is one of the standard higher-order methods on collections. We have not used it much so it is worth taking a minute to discuss. As you can tell from the name, `flatMap` is closely related to `map`. The `map` method takes each element of a collection, applies some function, and makes a new collection that has the results of that function application. The `flatMap` does basically the same thing only it expects that the function passed in is going to return collections. Instead of returning a collection of collections, as `map` would do, `flatMap` will flatten out all of the inner collections into one long collection. If you use map on the sequence of lines and use the same `map` function, you will get a `Seq[Array[String]]`. Each element of the sequence will contain an array of the words from that line. However, that is not quite what we want. We want a simple sequence of words, not a sequence of arrays of words. This is what `flatMap` does for us. It puts each of the arrays end to end in the new sequence so that we get a `Seq[String]`.

If we knew that the file only included simple words in lowercase we could stop there. However, most text files will includes capitalization and punctuation as well. This would mess up the set because "Hi" is not equal to "hi" and the both would appear in the result when we want only one. Similarly, the word "dog" would be different than "dog," or "dog." if the word happened to appear directly before a punctuation mark. The second line of the second statement includes logic to deal with this. Each of the words that the file was broken into is passed through a map. That map filters out any non-letter characters and converts the resulting strings to lower case. The filtering of non-letter characters is perhaps too aggressive because it removes things like apostrophes in contractions, but the result it provides is sufficiently correct for our purposes.

The last thing that happens in the second statement is that the sequence is converted to a `Set`. This gives us the type we desired and removes any non-unique elements by virtue of being a `Set`.

## 20.3 Maps

Another collection type that is extremely useful, probably more so than the `Set` in most programs, is the `Map`. Like the `Set`, the term `Map` has origins in math. A mapping in mathematics is something that takes values from one set and gives back values from another set. A function in math is technically a mapping. The `Map` collection type is not so different from this. It maps from one type, called the key type, to another type called the value type. The key and value types can be the same, but they are very often different.

To help you understand maps, let's look at some examples. We will start with a statement to create a new map.

```scala
scala> val imap = Map("one" -> 1, "two" -> 2, "three" -> 3)
imap: scala.collection.immutable.Map[java.lang.String,Int] = Map((one,1), (two,2),
(three,3))
```

The Map type takes two parameters. In this example they are String and Int. The values passed in to build the Map are actually tuples where the key is the first element and the value is the second element. In this example we used the -> syntax that was discussed in chapter 3. This syntax was added to the Scala libraries for this exact purpose. You can read this as making a map the String "one" maps to the Int 1 and so on.

When you index into a map you do so with values of the key type. What you get in return is the corresponding value object.

```scala
scala> imap("two")
res0: Int = 2
```

If you like, you can think of a map as a collection that can be indexed by any type that you want instead of just the integer indexes that were used for sequences. If you try to pull out a key that is not in the map, you will get an exception. This works because the Map type defined an apply method like this.

```scala
def apply (key: A): B
```

The types A and B are the type parameters on Map with A being the key type and B being the value type.

In addition to allowing any value type for the key, the map also has the benefit that it does not require any particular "starting" value for the indexes. For this reason, you might sometimes want to build a map that uses an Int as the index. Consider this example.

```scala
scala> val imap2 = Map(10 -> "ten", 100 -> "hundred", 1000 -> "thousand")
imap2: scala.collection.immutable.Map[Int,java.lang.String] = Map((10,ten),
(100,hundred), (1000,thousand))
```

Technically you could build a sequence that has the values "ten", "hundred", and "thousand" at the proper indexes. However, this is very wasteful because there are many indexes between 0 and 1000 that you will not be using and they would have null references in them.

As with the Set type, you can add new key, value pairs to the map with the + operator.

```scala
scala> imap + ("four" -> 4)
res1: scala.collection.immutable.Map[java.lang.String,Int] = Map((one,1), (two,2),
(three,3), (four,4))
```

The key and value need to be in a tuple, just like when the original map was built. The parentheses in this sample are required for proper order of operation. Otherwise the + happens before the -> and the result is a (String,Int) that will look rather unusual.

You can also use the - operator to get a map with fewer elements. For this operation, the second argument is just the key you want to remove. You do not have to have or even know the value associated with that key.

```scala
scala> imap - "two"
res2: scala.collection.immutable.Map[java.lang.String,Int] = Map((one,1),
(three,3))
```

Here we remove the value 2 from the map by taking out the key "two".

As with the Set type, there are mutable and immutable flavors. As you can see from the examples above, the default for Map, like for Set, is immutable. To use the mutable version you should follow the same recommendation as was given above and import `scala.collection.mutable` and then refer to it as mutable.Map.

### 20.3.1 Looping Through a Map

You can use the higher-order methods or a `for` loop to run through the contents of a Map, but there is a significant difference between this and the other collections we have looked at. This is because the contents of the map are effectively tuples. To illustrate this, we’ll look at a simple for loop.

```scala
scala> for(tup <- imap) println(tup)
(one,1)
(two,2)
(three,3)
```

Each element that is pulled off the map is a tuple. This has significant implications when using higher order methods like map. The argument to map is a function that takes a single argument, but that argument is a tuple with a key-value pair in it. Consider the following code.

```scala
scala> imap.map(tup => tup._2 * 2)
res3: scala.collection.immutable.Iterable[Int] = List(2, 4, 6)
```

Because the argument, `tup`, is a tuple, we have to use the `._2` method to get a value out of it. The `._1` method would give us the key. The alternative is to make the body of the function longer and use a pattern in an assignment to pull out the values. For many situations this is not significantly better.

Running through a map works much better with a `for` loop because the `for` loop does pattern matching automatically as was discussed in section 8.3.5. This syntax is shown here.

```scala
scala> for((k,v) <- imap) yield v*2
res4: scala.collection.immutable.Iterable[Int] = List(2, 4, 6)
```

This syntax is not significantly shorter for this example though it can be in others and it is easier for most people to read. The real advantage is that you can easily use meaningful variable names. This example used `k` and `v` for key and value, but in a full program you could use names that carry significantly more meaning.

You might have noticed that both the example with map and with the `for` loop gave back lists. This is also a bit different as we are used to seeing this type of operation give us back the same type that was passed in. The problem is that to build a map we would need key, value pairs. The way the libraries for Scala are written, you will automatically get back a map any time that you use a function that produces a tuple.

```scala
scala> imap.map(tup => tup._1 -> tup._2 * 2)
res5: scala.collection.immutable.Map[java.lang.String,Int] = Map((one,2), (two,4),
(three,6))
```

```scala
scala> for((k,v) <- imap) yield k -> v*2
```
