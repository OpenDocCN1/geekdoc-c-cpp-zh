Shouldn't the two paths be equal? Well, the answer lies implicitly in our choice of words. Specifically, we are talking about paths but we are really dealing with paths here? A little more experimentation will provide us with the needed answers:

```
```scala
scala> val a = "/usr" / "bin"
a: scalabook.path.Path = /usr/bin
```
```

```
```scala
scala> val b = "/usr/bin"
b: java.lang.String = /usr/bin
```
```

So, a is a Path but b is a String and they cannot be equal, according to our definition of the equals method in Figure 8.1. The bottom line is that keeping in mind the types will make it a lot easier to reason about the values. If we had spotted that the path combination operator / produces values of type Path but "/usr/bin" is just a String, then everything would seem quite normal in the first place.

# 8.10 Algebraic abstractions

The compositional nature of paths should be more than evident right now. Thanks to the expressiveness of the Scala language, we have been able to define a special operator, /, that composes two paths and gives another path as the result. This operation of combining two objects and producing a third object of the same kind is ubiquitous, especially in mathematics: we can add, subtract, multiply real numbers. In Scala we can even define complex numbers that can behave like real numbers in writing algorithms with arithmetic operations such as the ones mentioned above. Another characteristic of the composition is that just as with high-school algebra

```
(x + y) + z = x + (y + z)
```

for any numbers x, y, z, a similar property holds for paths, so that

```
(p1/p2)/p3 = p1/(p2/p3)
```

for paths p1, p2 and p3. We can easily verify the latter:

```
```scala
scala> ( "usr" / "local" ) / "bin"
res0: scalabook.path.Path = usr/local/bin
```
```

```
```scala
scala> "usr" / ( "local" / "bin" )
res1: scalabook.path.Path = usr/local/bin
```
```

This very property of associativity alone is a rather important one and deserves special credit.