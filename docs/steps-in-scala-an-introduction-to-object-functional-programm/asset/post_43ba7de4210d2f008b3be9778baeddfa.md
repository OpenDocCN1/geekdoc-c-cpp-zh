
## 2.10 Sets

By following a tradition pioneered by Pascal, Scala provides sets as predefined structures. Technically, a set is a collection of pairwise different elements of the same type. In other words, there are no duplicate elements in a set. A set is either empty or it has elements. One can declare an empty set as follows:

```scala
var y : Set[Int] = Set()
```

The type annotation is necessary as the system needs to assign a concrete type to variable y. On the other hand, when declaring a nonempty set, the type annotation is not necessary:

```scala
var x = Set(1,3,5,7)
```

Given two sets, one should be able to compute their union and their intersection.3 Also, one should be able to check whether a set is empty or not and whether a set is a subset of another set (i.e., whether all elements of the first set are elements of the second set):

```scala
scala> var A = Set(1,3,5,10)
A: scala.collection.immutable.Set[Int] = Set(1, 3, 5, 10)

scala> var B = Set(0,2,4,10)
B: scala.collection.immutable.Set[Int] = Set(0, 2, 4, 10)

scala> A ** B //intersection
res0: scala.collection.immutable.Set[Int] = Set(10)

scala> A ++ B //union
res1: scala.collection.immutable.Set[Int] = Set(0, 4, 5, 10, 1, 2, 3)

scala> A subsetOf B //subsethood
res2: Boolean = false

scala> A.isEmpty
res3: Boolean = false

scala> A contains(5)
res4: Boolean = true
```

Variables A and B are of type Set[Int]. The operators ** and ++ denote set intersection and set union, respectively. As expected, operator subsetOf checks whether the left operand is a subset of the right operand; method isEmpty returns

3 Given two sets A and B, their union, A ∪ B, is a new set that contains the elements of both sets, while their intersection, A ∩ B, is a new set that contains all elements that belong to both sets.

| Method | Explanation |
| :--- | :--- |
| nextBoolean | Returns the next pseudorandom boolean value |
| nextBytes | Generates random bytes and places them into a user-supplied byte array |
| nextDouble | Returns the next pseudorandom double value between 0.0 and 1.0 |
| nextFloat | Returns the next pseudorandom float value between 0.0 and 1.0 |
| nextInt | Returns a pseudorandom integer value between 0 and the specified value |
| nextLong | Returns a pseudorandom integer value between 0 and the specified value |
| setSeed | sets a new seed for the random number generator |

true when a set is empty; and method contains returns true only if an element belongs to a set. It is also possible to create a set by successively adding elements to it as the following example shows:

```scala
var A : Set[Int] = Set()
for (i <- 1 to 20; if i % 2 != 0) A += i
```

The rest of this section presents two simple set manipulation examples.

Assume that we have a skiing competition⁴ and we want to determine the order in which contestants will set off. In the code that follows a set is used to hold the contestants. In addition, we use a (pseudo-)random number generator to solve our problem. Class Random, which is part of package scala.util, can be used to compute a sequence of pseudorandom numbers. Table 2.6 describes the methods this class defines. There are two ways to construct a new pseudorandom number generator: either by providing a seed or by not providing a seed. In the former case, every time we execute the code, it will produce the same “random” sequence. On the other hand, when we do not explicitly provide a seed, we get a different sequence each time the code is executed. Having said enough about “random” numbers, let us present a solution to the problem we posed at the beginning of this paragraph:

```scala
import scala.util.Random
var B : Set[Int] = Set()
for (i <- 1 to 50) B += Set(i)
var position = 0
var rnd = new Random()
```

```scala
do {
  var entrant = rnd.nextInt(50)+1
  if ( B.contains(entrant) ) {
    position += 1
    print(position); print(" ");
    println(entrant)
    B -= entrant
  }
} while ( ! B.isEmpty)
```

The expression B -= entrant removes the element on the right from the set on the left.

Exercise 2.25 Can you explain why we have used rnd.nextInt(50)+1 instead of rnd.nextInt(50)?

Exercise 2.26 In the previous example, people are identified with numbers. Modify the code so that B becomes a set of strings that are input interactively from the computer keyboard.

An integer number p is called prime if its only divisors are the numbers 1 and p. For example, numbers 5 and 7 are prime numbers while 4 and 9 are not (4 is divisible by 2 and 9 is divisible by 3). The sieve of Eratosthenes is an efficient algorithm that can be used to generate the prime numbers that are less than or equal to a positive integer N. The algorithm has as input a set of numbers that includes all integers greater than 1 and less than or equal to N. Then we gradually remove all numbers that are multiples of other numbers. For example, if the set contains p, then we should remove p^2,p^2+2p,... provided that all these numbers are less than or equal to N. The following program implements this idea and is based on a Pascal program presented in [4]:

```scala
var N = 100
var sieve = Set(2)
var n = 3
while ( n <= N ) {
  sieve = sieve + n
  n += 2
}
var p = 3
while ( p*p <= N ) {
  var step = p + p
  var s = p * p
  while (s <= N) {
    sieve = sieve - s
    s += step
  }
  do {
    p += 1
  } while (!sieve.contains(p))
}
println(sieve)
```

Exercise 2.27 The previous program is static, that is, every time it is executed it will print the same output. Make it dynamic.

## 2.11 Hash tables

Many popular languages, like Perl and Ruby, provide a generalization of arrays that are called hash tables. Instead of having as index only natural numbers, hash tables can have as index strings or any other object. Note that in Perl indices can only be strings while in Ruby any kind of object can serve as an index. In Scala hash tables can have objects of any type as indices, but, obviously, all indices have to have the same type. For some reason hash tables are called maps in Scala, but we will stick to the generally accepted term.

We can initialize hash tables either by creating an empty table or by initializing a new table. The following command creates a new empty hash table whose keys are strings and whose values are integers:

```scala
var A:Map[Char,Int] = Map()
```

Obviously, the following structure

```scala
var B:Map[Int,String] = Map()
```

is not particularly useful, unless we need to map specific numbers and not just a range of numbers to some strings. If we want to add a key-value pair to a hash table, we can use the operator +. As an example, suppose that A has keys Greek Acrophonic Attic digits and as values the corresponding Arabic numerals. Then hash table A should be initialized as follows:

```scala
A += ('I' -> 1)
A += ('T' -> 5)
A += ('A' -> 10)
A += ('H' -> 100)
A += ('X' -> 1000)
A += ('M' -> 10000)
A += ('I' -> 50)
A += ('I' -> 500)
A += ('I' -> 5000)
A += ('I' -> 5000)
```

Exercise 2.28 If you try this code, you will discover that Scala will complain about some illegal characters. Which are these illegal characters and why are they illegal?

Now if we want to find to which number corresponds a Greek Acrophonic Attic numeral, we can define a function as the following one:

```scala
def GAA2arabic(x:String): Int = {
  var sum = 0
  x.foreach(d => sum += A(d))
  return sum
}
```

Here method foreach scans all keys, thus, d takes the value of all keys in the table. Obviously, it is very straightforward to use this function as the following usage example shows:

```scala
println(GAA2arabic("ΔΙΤ"))
```

This command will print the number 16. Note that we have used the character Π instead of the character Γ, since Scala does not understand Unicode characters whose code point is above 65535.

Assume that we are developing an application that generates web pages. Since color is an important aspect of every serious web page, we could define a hash table to hold an association between names of colors and their hexadecimal representation like the following one:

```scala
var colors = Map("red" -> "#FF0000",
                 "azure" -> "#F0FFFF",
                 "peru" -> "#CD853F")
```

Method size returns the number of key-value pairs. For example, the code snippet that follows:

```scala
colors += ("indigo" -> "#4B0082")
println(colors.size)
```

will print the number four. One can check whether there is a particular key by using method contains as shown in the example that follows:
