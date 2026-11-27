```
scala> Nil
res3: Nil.type = List()
scala> if(0) { println("true") }
<console>:5: error: type mismatch;
 found   : Int(0)
 required: Boolean
 if(0) { println("true") }
     ^
scala> if(Nil) { println("true") }
<console>:5: error: type mismatch;
 found   : Nil.type (with underlying type object Nil)
 required: Boolean
 if(Nil) { println("true") }
     ^
a
```

So, a Nil is an empty list, and you can’t even test Nil or 0. This behavior is consistent with Scala’s strong, static typing philosophy. Nils and numbers are not booleans, so don’t treat them like booleans. With simple expressions and the most basic decision construct behind us, let’s move on to loops.

# Loops

As the next couple of programs get more complex, we’re going to run them as scripts. Like Ruby and Io, you’ll run them with scala path/to/program.scala.

You’ll see a number of ways to iterate over result sets in day 2 when we attack code blocks. For now, we’ll focus on the imperative programming style of loops. You’ll see that these look a lot like Java-style loop structures.

# First is the basic while loop:

```
Download scala/while.scala

def whileLoop {
  var i = 1
  while(i <= 3) {
    println(i)
    i += 1
  }
}

whileLoop
```

We define a function. As a side note, Java developers will notice that you don’t have to specify public. In Scala, public is the default visibility, meaning this function will be visible to all.

Within the method, we declare a simple while loop that counts to three. i changes, so we declare it with var. Then, you see a Java-style declaration of a while statement. As you can see, the code inside braces executes unless the condition is false. You can run the code like this: