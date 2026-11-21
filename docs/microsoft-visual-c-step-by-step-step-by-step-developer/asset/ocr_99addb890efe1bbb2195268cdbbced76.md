The following is a description of the elements that make up a method call:

+   - The **methodName** must exactly match the name of the method you’re calling. Remember, C# is a case-sensitive language.

+   - The **result =** clause is optional. If specified, the variable identified by **result** contains the value returned by the method. If the method is **void** (that is, it does not return a value), you must omit the **result =** clause of the statement. If you don’t specify the **result =** clause and the method does return a value, the method runs, but the return value is discarded.

+   - The **argumentList** supplies the information that the method accepts. You must supply an argument for each parameter, and the value of each argument must be compatible with the type of its corresponding parameter. If the method you’re calling has two or more parameters, you must separate the arguments with commas.

> **Important** You must include the parentheses in every method call, even when calling a method that has no arguments.

To clarify these points, take a look at the **addValues** method again:

```
int addValues(int leftHandSide, int rightHandSide)
{
    // ...
}
```

The **addValues** method has two **int** parameters, so you must call it with two comma-separated **int** arguments, such as this:

```
addValues(39, 3); // okay
```

You can also replace the literal values 39 and 3 with the names of **int** variables. The values in those variables are then passed to the method as its arguments, like this:

```
int arg1 = 99;
int arg2 = 1;
addValues(arg1, arg2);
```

If you try to call **addValues** in some other way, you will probably not succeed for the reasons described in the following examples:

```
addValues; // compile-time error, no parentheses
addValues(); // compile-time error, not enough arguments
addValues(39); // compile-time error, not enough arguments
addValues("39", "3"); // compile-time error, wrong types for arguments
```

The **addValues** method returns an **int** value. You can use this **int** value wherever an **int** value can be used. Consider these examples:

```
int result = addValues(39, 3); // on right-hand side of an assignment
showResult(addValues(39, 3)); // as argument to another method call
```

The following exercise continues with the Methods application. This time, you’ll examine some method calls.