```
while (s <= N) {
  sieve = sieve - s
  s += step
}
do {
  p += 1
}while (!sieve.contains(p))
}
println(sieve)
```

Exercise 2.27 The previous program is static, that is, every time it is executed it will print the same output. Make it dynamic.

# 2.11 Hash tables

Many popular languages, like Perl and Ruby, provide a generalization of arrays that are called hash tables. Instead of having as index only natural numbers, hash tables can have as index strings or any other object. Note that in Perl indices can only be strings while in Ruby any kind of object can serve as an index. In Scala hash tables can have objects of any type as indices, but, obviously, all indices have to have the same type. For some reason hash tables are called maps in Scala, but we will stick to the generally accepted term.

We can initialize hash tables either by creating an empty table or by initializing a new table. The following command creates a new empty hash table whose keys are strings and whose values are integers:

```
var A:Map[Char,Int] = Map()
```

Obviously, the following structure

```
var B:Map[Int,String] = Map()
```

is not particularly useful, unless we need to map specific numbers and not just a range of numbers to some strings. If we want to add a key-value pair to a hash table, we can use the operator +. As an example, suppose that A has keys Greek Acrophonic Attic digits and as values the corresponding Arabic numerals. Then hash table A should be initialized as follows:

```
A += ('I' -> 1)
A += ('T' -> 5)
A += ('A' -> 10)
A += ('H' -> 100)
```