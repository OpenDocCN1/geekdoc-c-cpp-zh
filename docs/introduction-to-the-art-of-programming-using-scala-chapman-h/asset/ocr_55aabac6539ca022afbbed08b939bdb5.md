value. Doing it on the same machine a second time will even produce a different value.
This code has what is called a race condition, a problem that is discussed in detail in
chapter 21. For the time being, you can consider using par when you are not mutating
values. If it is part of a for loop, you should probably be using yield.

# 8.5 Testing

We have now gotten to the point where you can write programs of reasonable complexity.
You know most of the constructs that exist in the Scala programming language. As soon as
you start writing larger programs, there are some new elements of the programming process
that becomes more significant such as testing and debugging.

Just because you have written the code and it compiles and runs does not mean that
it is correct. To determine if it actually does what you want it to you need to test it. This
means that you need to run the code with a variety of different inputs to make sure that
they all work and then fix the problems when they do not.

The first part of this, running the program with different inputs is called testing. The
challenge in testing is trying to figure out what inputs make good tests. When you are
testing code you are actually looking for inputs that will break what you have written. You
want to give it some things that you know it will work on, but you also want to give it some
things that you think might break it. In addition, a good set of tests will go through all of
the functionality of the code.

Thinking of things that will break the code often involves looking for boundary conditions.
Things that are right at the edge of valid input. For example, if you have a function
that takes an Array or a List, what happens if the List or Array you pass in is empty?
You want to check different small number input sets as well as large ones. If the code takes
numeric values, does it work for both positive and negative? What about zero? Giving you
back answers that are wrong or do not make sense can be worse than crashing. If the input
is a String, what happens when the String is empty?

There are some situations where you will be certain that the input has a particular
structure. In other situations the input will be coming from a user who might give you
something that is not quite what you expected. Even when the input is coming from another
part of the program and something that you think will have the right format, there can be
cases that you have not considered. Good testing will help you find these situations.

If parts of your code require that certain things be true, you can use the require function
in Scala to force the program to terminate if a condition is violated. You can call require
with just a Boolean argument. If the Boolean is false, the program will terminate. The
termination can be made more informative by providing a second argument that is a message
to give the user if the requirement fails. The following shows how this might be used.

```
def weightedAverage(values:Array[Double],weights:Array[Double]):Double = {
  require(values.length==weights.length,
    "Must have same number of values and weights.")
  require(weights.length>0,"Average of zero values not defined.")
  require(weights.sum!=0.0,"Sum of weights can't be zero.")
  for((v,w) <- values.zip(weights)) yield v*w).sum/weights.sum
}
```