# Java and Scala Compared on Red-Black Tree Tests

![](bbox=[0.16, 0.1, 0.87, 0.41])

# Figure A-1. Java and Scala Red-Black Insert and Get Performance

The matrix multiply test requires nested loops. This makes a good test to understand the performance of Scala loops. Scala’s for-comprehensions are actually “syntactic sugar” for higher-order methods. The for-comprehension is a general construct that can be used for iteration over a variety of types and can include filtering of iterated types as well. This results in a very compact syntax for a sequence of more complex operations, but it has the downside effect that a simple sequential integer-based iteration is not translated as a simple byte-code loop.

There has been much discussion of this issue.80,81 The compiler, as of Scala 2.10.2, still generates code with the slower for-comprehension for integer-based looping. However, there is a Scala compiler addition targeted for Scala 2.11 that will perform the desired optimization.82

Figure A-2 compares the Java matrix multiply test described in the body of this report to its Scala counterpart. For Scala, a test was run using a for-comprehension and another by converting the loop into a while-loop. One can see that the for-comprehension had poor performance for N < 18. On the other hand, the Scala while-loop-based implementation performed nearly the same as the Java implementation.

+   - 80 See two of many discussions at <http://stackoverflow.com/questions/6146182/how-to-optimize-for-comprehensions-and-loops-in-scala> and <https://groups.google.com/forum/#topic/scala-user/hq0TXLxVRJg>.
+   - 81 See the ticket. <https://issues.scala-lang.org/browse/SI-1338>.
+   - 82 “ScalaCLPlugin,” < http://code.google.com/p/scalac/wiki/ScalaCLPlugin >