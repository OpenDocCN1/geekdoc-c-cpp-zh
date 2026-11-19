- If the argument is not moved toward the base case it can result in an infinite recursion.

+   - Recursion can also be done on user input when we do not know in advance how many times something should happen.
+     - Reading from input is a mutation of the state of the input.
+     - Functions that use this might not take an argument if they read from standard input.
+     - The base case occurs when a certain value is input.

+   - It is inefficient to make copies of code that only differ in slight ways. This can often be dealt with by introducing an abstraction on the things that are different in the different copies.
+     - When used with recursion, this is done by passing in other arguments that tell the code what to do in the parts that were different in the different copies.
+     - Values can easily be passed through with parameters of the proper value type.
+     - Variations in functionality can be dealt with by using parameters of function types. This makes the abstract versions into higher-order functions.

+   - There is another type of conditional construct in Scala called match.
+     - A match can include one or more different cases.
+     - The first case that matches the initial argument will be executed. If the match is used as an expression, the value of the code in the case will be the value of the match.
+     - The cases are actually patterns. This gives them the ability to match structures in the data and pull out values.
+       * Tuples can be used as a pattern.
+       * Lowercase names are treated as val variable declarations and bound to that part of the pattern.
+       * You can use _ as a wildcard to match any value that you do not need to give a name to in a pattern.
+     - After the pattern in a case you can put an if guard to further restrict that case.

# 6.8.3 Self-Directed Study

Enter the following statements into the REPL and see what they do. Try some variations to make sure you understand what is going on. Note that some lines read values so the REPL will pause until you enter those values. The outcome of other lines will depend on what you enter.

```
scala> def recur(n:Int):String = if(n<1) "" else readLine()+recur(n-1)
scala> recur(3)
scala> def recur2(n:Int,s:String):String = if(n<1) s else recur2(n-1,s+readLine())
scala> recur2(3,"")
scala> def log2ish(n:Int):Int = if(n<2) 0 else 1+log2ish(n/2)
scala> log2ish(8)
```