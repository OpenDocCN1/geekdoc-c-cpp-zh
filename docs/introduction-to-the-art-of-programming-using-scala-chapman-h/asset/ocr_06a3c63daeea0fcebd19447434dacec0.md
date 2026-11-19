- You can also place variable declarations in the specification of a for loop. This can help make the code shorter, easier to read, and faster.

+   The type parameters on collections can themselves be other collections. This allows for the creation of multidimensional Arrays and Lists in Scala. The fill and tabulate methods can produce these by passing the proper number of arguments into the first argument list.

+   Testing is an essential part of software development. This is where you run the program using various inputs to make certain that does not fail and produces the correct output. Proper testing should exercise all parts of the code. It is generally impossible to test all paths through the code, though good coverage for that is also ideal. Challenging test cases often include boundary values.

# 8.7.3 Self-Directed Study

Enter the following statements into the REPL and see what they do. Some will produce errors. You should try to figure out why. Try some variations to make sure you understand what is going on.

```
scala> var i = 0
scala> while(i<20) {
  println(i)
  i += 2
}
scala> while(i<30) {
  println(i)
}
scala> do {
  println(i)
  i -= 1
} while(i>0)
scala> var resp = ""
scala> do {
  println("Go again? (Y/N)")
  resp = readLine()
} while(resp=="Y")
scala> 1 to 10
scala> 1 to 10 by 2
scala> 0.0 to 1.0 by 0.1
scala> for(i <- 1 to 10) println(i)
scala> for(i <- 1 to 10; yield i
scala> for(i <- 1 to 5; j <- 2 to 4) println(i+" "+j)
scala> val tuples = for(i <- 1 to 5; j <- 2 to 4) yield (i,j)
scala> for((n1,n2) <- tuples) yield n1*n2
scala> val twod = List.fill(6,4)(99)
scala> val mult = Array.tabulate(10,10)((i,j) => i*j)
scala> mult(3)(4)
scala> two(1)
```