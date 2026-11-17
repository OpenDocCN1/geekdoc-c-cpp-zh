If the output cell of the above expression—the interactive model created by **Manipulate**—was copied to a new notebook, and the Mathematica session was ended, and the new notebook was reopened later, then the interactive model would no longer function because Mathematica would not remember the definition of the function f.

There are two different strategies that can be employed to use **Manipulate** with user-defined functions. The first is to use **Initialization**, which allows the definition of symbols to be performed when the **Manipulate** command is evaluated. The syntax for **Initialization** uses **RuleDelayed**, which is more commonly input using the escape sequence Esc :> Esc and automatically converted to :> as its shorthand form. In the following example, the **Initialization** option setting is placed on its own line for the sake of clarity.

```
Manipulate[
 Plot[{f[a * x], {x, -4, 4}, PlotRange -> {0, 25}],
 {a, -1, 1},
 Initialization :> (f[x_] := 2 x^2 + 2 x + 1)]
```

![](bbox=[0.17, 0.45, 0.66, 0.75])

Now if the output (or the input and output) is copied into a new document, saved and reopened at a later time, the **Manipulate** model will work. The function definition for f in the **Initialization** option is the initial state for the **Manipulate** function. If the function f is redefined in another section of the notebook, that new definition will apply to the **Manipulate** object as well.