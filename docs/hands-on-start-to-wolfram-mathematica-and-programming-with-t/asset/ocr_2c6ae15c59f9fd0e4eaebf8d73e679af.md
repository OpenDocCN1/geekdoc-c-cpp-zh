These rules make it very easy to identify Wolfram Language commands when looking at a notebook or reading through code, even if the command name itself is unfamiliar. For example, in the following input, it is obvious that Expand is a Wolfram Language command, since it is capitalized and has a pair of square brackets enclosing an argument. (An argument is just terminology to describe what is going to be operated on by the command.)

```
Expand[(a + b) ^ 10]
```

Oftentimes, a single input cell will contain multiple Wolfram Language commands, but these same rules can be used to identify separate commands and their respective arguments.

```
Plot[Sin[x], {x, 0, 2 Pi}]
```

![](bbox=[0.15, 0.36, 0.53, 0.51])

Here it can be seen that two commands are being used: Plot and Sin. The Sin command has a single argument, which is x, and its form Sin[x] illustrates the rules about command names starting with capital letters and square brackets surrounding function arguments. The Plot command has two arguments: Sin[x] and {x, 0, 2 Pi}, the second of which illustrates the rule that lists are enclosed with curly braces.

> In the preceding example, you can figure out where the Sin command “ends” by triple-clicking the command name, which will highlight the entire command, including its opening and closing brackets and all of its arguments inside the brackets. This is really useful if you are working with a block of code and need to quickly see where one command ends and the next one begins.