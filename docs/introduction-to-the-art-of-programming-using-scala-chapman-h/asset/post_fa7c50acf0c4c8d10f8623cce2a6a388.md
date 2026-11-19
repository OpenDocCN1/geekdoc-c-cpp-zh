
```
88417619937970195454361600000
304888344611713860501504000000
10888869450418352160768000000
403291461126605635584000000
15611210043330985984000000
620448401733239439360000
265826157838849766400000
1124000727777607680000
51090942171709440000
2432902008176640000
1216451004088320000
6402373705728000
355687428096000
20922789888000
1307674368000
```

```
scala> for(i <- 10 to 15 by -1 par) println(fact(i))
1124000727777607680000
51090942171709440000
2432902008176640000
1216451004088320000
6402373705728000
355687428096000
20922789888000
1307674368000
```

The factorial on BigInt is used in part because it is fairly slow. In the first version, everything runs in the way that you expect and the values of 30! down to 15! are printed in order. With the addition of par, the values are no longer printed in order. Instead, the work is broken up into different threads and each value prints after it has been calculated. The biggest values take longer to calculate so they are not the first ones to print.

While you can use this to speed things up, it has to be done with care. To get some idea of why this is, consider the following few lines typed into the REPL.

```
scala> var count = 0
count: Int = 0
scala> for(i <- 1 to 1000000 par) count +=1
scala> count
res0: Int = 930420
```

At the end of this, count should be 1000000, but it is not. It is about 70000 shy of that. Were you to do this on your own machine, you would certainly get a different value. Doing it on the same machine a second time will even produce a different value.
This code has what is called a race condition, a problem that is discussed in detail in chapter 21. For the time being, you can consider using par when you are not mutating values. If it is part of a for loop, you should probably be using yield.

## 8.5 Testing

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

This function is intended to take the weighted sum of a set of values. There are a number of requirements on the values passed into it. There are three `require` calls that make sure that each of these is `true` before it calculates the value. This might seem like a lot of extra typing, but if you put calls to `require` in your code whenever there is a requirement, you will find that it makes the debugging process a lot easier.

The other part of testing is coverage. Showing that the code works for one test input is not sufficient to show that it is really correct. How many tests do you have to write to feel confident that your code works? One of the challenges of Computer Science is that you can not, in general, prove that programs are correct. This was one of the earliest results of Computer Science and is still a fundamental aspect of the theory of the field.3 Certainly, some programs can be proved to be correct, but generally the best we achieve is to show that our programs work across a broad range of inputs.

There are some criteria, beyond looking for boundary cases, you can use to determine if you have enough tests. The metric to determine this is called code coverage. You want to know what fraction of your code has been executed by the tests. There are a number of different code coverage metrics that can be used.

- Function coverage - Has every function been called?
- Statement coverage - Has every statement been executed?
- Decision coverage - Has every option in branching structures (`if` and `match`) been executed?
- Condition coverage - Has every Boolean subexpression evaluated as both `true` and `false`?
- Condition/decision coverage - Combination of the two above.
- Loop coverage - Has every loop been executed zero, one, and more than one times?
- Path coverage - Has every path through part of the code been executed?

The more complete the coverage your test set has, the more confident that you are that your code is correct. The levels of coverage higher in this list are basically minimal standards. If your tests have not gone to every function or every statement, then there are parts of the program that you simply have not tested. Going beyond those you start looking at different ways for things to happen. There are often several different places from which a function can be called. Covering decisions will make sure that you have called them from different locations. Covering conditions makes sure that all the possibilities for why different parts of the code might be reached have been exercised.

If you stop and think about it, you will probably realize that getting condition/decision coverage requires quite a few test cases. Even these options potentially leave a lot of possibilities unchecked as they do not force loops to happen different numbers of times.

3The proof itself was due to Alan Turing showing that you can not write a program that will take any program and an input and determine if the program terminates when run on that input. This is called the "Halting Problem". The implication is that you can not, in a completely general way, even show that your program will terminate, much less give the right answer assuming it does stop. There are ways of writing the proof that avoid the use of recursion and even the use of a `for` loop. The proof uses the nice thing about `for` loops is that they do always terminate as long as they are run on finite collections. It should also be mentioned that while there is no completely systematic way to prove programs correct, there is a significant amount of work that has gone into proofs of correctness. Unfortunately, proving a program or algorithm correct is often challenging so it is only done for small algorithms or when it is absolutely required. Making this more applicable to general programming could be a significant boost to a world that is increasingly dependent on the proper functioning of programs.
