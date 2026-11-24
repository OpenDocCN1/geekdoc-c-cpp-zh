```
cout << " Welcome Home!" << endl;
LineCount = 4;
PrintLines(LineCount);
return 0;
}
```

In this version, each time `main` calls `PrintLines`, a copy of the value in `lineCount` is passed to the function to initialize the parameter `numlines`. As you can see, the argument and the parameter can have different names.

`NewWelcome` illustrates that a function can be called from many places in `main` (or from other functions). If a task must be done in more than one place in a program, we can avoid repetitive coding by writing it as a function and then calling it wherever we need it.

If more than one argument is passed to a function, the arguments and parameters are matched by their relative positions in the two lists. For example, if you want `PrintLines` to print lines consisting of any selected character, not only asterisks, you could rewrite the function so that its heading is

```
void PrintLines(int numlines, char whichChar)
```

A call to this function might look like this:

```
PrintLines(3, '^');
```

The first argument, 3, is matched with `numlines` because `numlines` is the first parameter. Likewise, the second argument, `'*'`, is matched with the second parameter, `whichChar`.

+   - 8.21 When a function call is encountered where does control pass to? (p. 359)
+   - 8.22 When a function returns where is control passed to? (p. 359)
+   - 8.23 What is the difference between a function argument and a function parameter? (p. 361)
+   - 8.24 If more than one argument is passed to a function in what order are they matched with the parameters? (p. 362)

# 8.3 Syntax and Semantics of Void Functions

# Function Call (Invocation)

As we've seen, to call (or invoke) a void function, we use its name as a statement, with the arguments in parentheses following the name. Here is the syntax template of a function call to a void function:

FunctionCall (to a void function)

```
FunctionName ( ArgumentList );
```

Note that the argument list is optional, but the parentheses are required even if the list is empty.

If the list includes two or more arguments, you must separate them with commas. Here is the syntax template for ArgumentList:

ArgumentList

```
Expression , Expression ...
```