
```
if (!colors.contains("green"))
println("Error: \"green\" is not defined!\n")
```

If we want to remove one or more pairs from a hash table, we can use the operator minus as is shown in the example that follows:

```
colors -= "azure"
if (!colors.contains("azure"))
println("Pair for \"azure\" has been removed.\n")
```

The condition evaluates to true and, consequently, a message is printed on the computer screen. Although it is not particularly useful to delete all entries from a hash table, the following code achieves this task:

```
colors.keys.foreach( c => colors -= c )
```

Method keys generates a special data structure from all the keys of the table. One can easily process the elements of such a data structure, which is known as an iterator exactly for this reason. In fact, even a hash table is an iterator, but one that returns pairs. Thus, the code that follows does exactly what the previous command does:

```
colors.foreach( c => colors -= c._1 )
```

If a hash table is empty, then method isEmpty will return true. For example, if the following code is executed after the previous command has been executed

```
if (colors.isEmpty)
println("Hash table is empty.")
```

the condition will evaluate to true and the corresponding message will be printed on the computer screen. Method values returns an iterator data structure that contains all values that are stored in a hash table.

## Exercise 2.29 The expression x.toInt yields the Unicode code point of a Char object x. Create a hash table that has as keys the letters of a string and as values their Unicode code points.

Assume that the hash table from the previous exercise is called letters. Then the following code sums up the values of the table:

```
var sum = 0
letters.values.foreach(v => sum += v)
println(sum)
```

Method elements creates an iterator that consists of all pairs that make up a particular hash table. Following the previous example, we can print all pairs of table letters with this command:

```
letters.elements.foreach(println)
```

Let us conclude this section with an interesting example that we have borrowed from the Rosetta Code web page^5: Given two arrays of equal length, create a hash table which has as keys the elements of the first array and as values the elements of the second array. The code snippet that follows solves this problem:

```
val keys = Array(1, 2, 3)
val values = Array("A", "B", "C")
val hash_table = Map(keys.zip(values) : _*)
```

Note that expression keys.zip(values) creates an array of pairs, while on the other hand Map expects a sequence of pairs. By now, it should be obvious that the symbol : is used to specify the type of a variable or expression. In this case the type is :_* which is read as Seq[_], that is, a finite sequence of elements of any (compatible) type. In general, if T is a type name, then T* is a shorthand of Seq[T]. This is the trick employed to declare a function or method with a variable number of arguments or varargs, as they are usually called in computer jargon. In the example above, using this trick we make the language processor “think” that the array of pairs is actually a sequence of pairs, which is exactly what Map expects. Roughly, we can say that sequences, that is, objects of type Seq[T], are generalized lists. Therefore, we will not say much more about them.

## 2.12 Memo functions

A memo function is one that “remembers” values it has already computed. Typically, memo functions involve some “benign side effects” [15, 39], though they can be implemented in purely functional languages (see section 3.10^). In Scala the easiest way to implement the equivalent of a memo function is to define a class which computes the required value by looking up a hash table that is defined in the companion object of the class. Hash tables are ideal since their keys can assume any possible value and are dynamic in the sense that their size is not predefined. As an example, we show how to write a memo function that computes any Fibonacci number. The Fibonacci numbers are a sequence of numbers that was discovered by the Italian mathematician Leonardo Fibonacci. The first number of the sequence is 0, the second number is 1 and each subsequent number is equal to the sum of the previous two numbers of the sequence, that is, \(F_n = F_{n-1} + F_{n-2}\), where \(F_i\) is the \(i\)th Fibonacci number. Let us now provide a concrete implementation of a memo function in Scala.

First we define the companion object where we define the hash table where our program stores the Fibonacci numbers computed so far. We know the first and the second numbers and the third number is obviously equal to the second, so initially we store these three numbers in the table:

```
object Fibonacci {
    var F = Map(0 -> 0,
        1 -> 1,
        2 -> 1)
}
```

Our class will have only one method and no fields. We have chosen to implement a simple algorithm and leave any possible improvements as an exercise to the reader. First we check to see whether the requested number has been computed or not. If it has not been computed, then we find the first number in the sequence that has not been computed. Obviously, this number is less than or equal to the requested number. Next, we compute all numbers that are less than or equal to the requested number using the formula \(F_n = F_{n-1} + F_{n-2}\). In the end, the method returns the requested Fibonacci number. The code that corresponds to this discussion is shown in Figure 2.1.

```
class Fibonacci {
    def num(n : Int): Int = {
        if ( ! Fibonacci.F.contains(n) ) {
            var k = 3
            while ( Fibonacci.F.contains(k) ) {
                k += 1
            }
            while ( k <= n ) {
                Fibonacci.F += (k -> (Fibonacci.F(k - 1) +
                    Fibonacci.F(k - 2)));
                k += 1
            }
        }
        return Fibonacci.F(n)
    }
}
```

Figure 2.1 A memorized version of a function that computes the Fibonacci numbers.

Now consider the following commands:

```
var A = new Fibonacci
println("fib(12)=" + A.num(12))
println("fib(6)=" + A.num(6))
println("fib(4)=" + A.num(4))
```

The last two commands compute nothing since the corresponding Fibonacci numbers had been computed by the second command.

## Exercise 2.30 Write a memo function that computes the factorial of an integer number; that is, given a number n the function should compute the product 1 · 2 · 3 ··· (n − 1) · n.

## 2.13 Lists

Lists are the most important data structure of functional programming languages. Also, Lisp is a programming language where programs as well as data are represented as lists. Strictly speaking, Lisp's programs and data are both s-expressions, which is a form of tree structure (see Definition 2 on page 101). Roughly, a list of objects of some type A is a data structure that is either empty or else it is nonempty and consists of an object, called the head of the list, and another list of objects, called the tail of the list. The empty list is specified by Nil, which is an object that represents any empty list. An entity, for example the number one, and the empty list make a list with only one element. The method ::, pronounced cons, transforms an object and a list into a new list whose head is the object and whose tail is the first list. Thus, the code

```
var A = 1 :: Nil
var B = 2 :: A
var C = 1 :: 2 :: 3 :: Nil
println(A)
println(B)
println(C)
```

will print

```
List(1)
List(2, 1)
List(1, 2, 3)
```

Alternatively, one could use the following definitions for variables A, B, and C:

```
var A = List(1)
var B = List(2, 1)
var C = List(1, 2, 3)
```

Writing down explicitly the elements of a list is not the best way to create a list. As an alternative solution, one can use a `for` comprehension to specify the elements of a list implicitly. For example, the following code creates a list that contains all whole numbers from one to ten:

```
var A: List[Int] = Nil
for (i <- 10 to 1 by -1) A = i :: A
```

Here the keyword by is used to specify the iteration step. If we print list A, we will get

```
List(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
```

An easier way to create the same list is shown below:

```
var A = range(10, 1, -1)
```

Function range creates a sorted list of integers in a specified range. The third argument is the step. If we omit the third argument, this function creates a sorted list of _all_ integers in the specified range.

## Exercise 2.31 Consider the following code snippet:

```
var B: List[Int] = Nil
for (i <- 0 to 20 by 2) B = i :: B
println(B)
```

After the execution of this code, what will be printed on the computer screen?

In general, when processing a list, one first needs to specify how the head of the list will be processed and then how the tail will be processed. Since the tail is a list, this implies that the processing will stop once we have to process an empty list. This implies that the most natural way to process a list is by using a recursive procedure. As a first example, let us see how one can compute the length of a list of integers:

```
def Length(A: List[Int]): Int =
  if (A.isEmpty)
    0
  else
    1 + Length(A.tail)
```

Given a list A, its length is computed by A.length, nevertheless, we present this example for purely pedagogical reasons. This function examines the list and if it is empty (method isEmpty returns true if the list is empty), it returns zero since the length of an empty list is zero. If the list is not empty, then it returns one plus the length of the tail. Methods head and tail return the head and the tail of a
