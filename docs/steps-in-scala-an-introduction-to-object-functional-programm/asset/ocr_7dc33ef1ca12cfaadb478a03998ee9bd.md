which clearly implies that Scala provides some built-in control structures. In this section, we are going to describe some basic built-in control structures.

A conditional control structure allows one to control the flow of the code that is executed based on different conditions in the program, input taken from the user, etc. On the other hand, a conditional expression is an expression one can use to select between values based on a condition. Scala provides a conditional control structure that can also be used as a conditional expression. The following example shows the dual nature of the if structure:

```
scala> var x = 5
x: Int = 5
```

```
scala> if (x > 0) println("positive") else println("negative")
positive
```

```
scala> println(if (x>0) "positive" else "negative")
positive
```

The general forms of the if structure are

| | |
|---|---|
| if (condition) then-part else optional-else-part | if (condition) then-expression else optional-else-expression |

In both cases, the optional part appears only if the else keyword is present. In addition, in either part if one wants to execute more than one command, these commands must be enclosed in curly brackets. Also, note that if one wants to have more than one command in one line, these commands must be terminated by a semicolon (;). However, note that the last "command" of each clause of a conditional expression must be of the same type and they should yield a value not of type Unit. Clearly, if they return a value of type Unit, it is better to transform the conditional expression to a conditional command. Here is a relatively simple example that demonstrates these points:

```
var x = 6
var y = if (x > 6 ) {
  x += 1
  3
}
else {
  x += 2; 4
}
println("x=" +x+ " y=" +y)
```