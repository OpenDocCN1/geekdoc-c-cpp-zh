will not be divisible by any of the \( p_i \) values and must therefore be prime. Since \( P > p_n \) the original assumption that \( p_n \) is the largest prime must be false.

Now that we have had a little refresher on primes, we can write some code that deals with primes. For this section it will be sufficient to just write a function called `isPrime` that tells us whether or not a number is prime. Thanks to the `Range` type and the higher-order methods present in Scala, this can be done in one line.

```
```scala
def isPrime(n:Long):Boolean = (2L until n).forall(n % _ == 0)
```
```

This code takes all the numbers between 2 and n-1 and checks whether n is divisible by any of them. If a divides evenly into b then b%a==0. As long as that is not true for any of the values between 2 and n-1 then the number is prime. This code uses the type `Long` because we really want to have the ability to use it on very large numbers.

While this code is easy to write, it is also inefficient, particularly in the cases where n is prime. The reason is that we really do not need to go up to n-1. If there is not a divisor less than the square root of n, there can not be one above that. If n were really large, the difference between n and the square root of n would be significant. A more efficient function can be written in the following way.

```
```scala
def isPrime2(n:Long):Boolean = {
  var i=2
  while (i*i<=n && n%i!=0) i+=1
  n%i!=0
}
```
```

A `Range` type could have been used with a square root function, but the `math.sqrt` function works with `Double`s that introduce difficulties we did not want to deal with here.

# ## 9.6 End of Chapter Material

# ### 9.6.1 Summary of Concepts

+   • Files are important to real applications as values stored in memory are lost when a program terminates. Files allow data to persist between runs. They can also be used as a source of large data sets.

+   • Minimal file interactions can be accomplished with I/O redirection. This approach comes with significant limitations for interactive programs.

+   • Large groups of code, like the libraries for Scala and Java, have to be broken into pieces. Packages are groups of code that have common functionality.

+   • Names that include full package specifications can be very long. `import` statements can be used to allow the programmer to use shorter names.

+   • One way to read from files is using `scala.io.Source`.

+   – A call to `Source.fromFile` will return an instance of `BufferedSource` that pulls data from the file.

+   – `Source` is an `Iterator[Char]`. The `Iterator` part implies that it is a collection that is consumed as values are pulled off it. It gives individual characters.