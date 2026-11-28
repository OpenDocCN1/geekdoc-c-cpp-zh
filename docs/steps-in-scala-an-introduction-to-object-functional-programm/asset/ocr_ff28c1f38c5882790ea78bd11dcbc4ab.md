The general structure of the program evaluator follows:

```
```
def eval(commands: List[Command]): Unit = {
  if (! commands.isEmpty) {
    commands.head match {
      . . . . . . . .
    }
    eval(commands.tail)
  }
}
```
```

If the list is not empty, the evaluator needs to find what kind of command represents the head of the list (i.e., the first command of the program) and then to evaluate it. In the end, the program evaluator recursively evaluates the rest of the program. Let us now show how each case should be handled. We start by showing how an output command should be implemented:

```
```
case WRITEcomm(myvar) => if ( ! ST.contains(myvar) )
                             ST += (myvar -> 0)
                             println(ST(myvar))
```
```

Since variables are not declared, it is quite possible that some variable is used for the first time in the output command. Therefore, we need to add into the symbol table variables that have not been used before. The next step is simple: just print the value of the variable.

As shown below, the code for the output command is more complicated:

```
```
case READcomm(myvar) =>
    if ( ! ST.contains(myvar) )
      ST += (myvar -> 0)
      print("? ")
      var x = readInt()
      if (x < 0) {
        println("***ERROR: Number cannot be negative")
        return
      }
    else
      ST += (myvar -> x)
```
```

As in the case of the output command, it is necessary to ensure that the variable used is in the symbol table. Next, we use a standard Scala method to input the value of the variable which must be an integer greater than or equal to zero.