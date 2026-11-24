# # Passing Information to a Function

You can pass information to functions for them to work on. To do so, enter a parameter name for each piece of information you’ll be passing into the function. A parameter name is the same as a variable name. You can make it up yourself. Use lowercase letters, no spaces or punctuation. Ideally, the parameter should describe what’s being passed in, for code readability, but you can use generic names like x and y, if you prefer.

Any name you provide as a parameter is local only to that function. For example, if you have a variable named x outside the function, and another variable named x that’s inside the function, and changes you make to x inside the function won’t affect the variable named x that’s outside the function.

The technical term for the way variables work inside functions is _local scope_, meaning the scope of the variables’ existence and influence stays inside the function and extends out no further. Variables that are created and modified inside a function literally cease to exist the moment the function stops running, and any variables that were defined outside to the function are unaffected by the goings-on inside the function. This is a good thing, because when you’re writing a function, you don’t have to worry about accidentally changing a variable outside the function that happens to have the same name.

![](bbox=[0.13, 0.5, 0.2, 0.58])

A function can _return_ a value, and that returned value is visible outside the function. More on how all that works in a moment.

As an example, let’s say you want the `hello` function to say `hello` to whoever is using the app (and you have access to that information in some variable). To pass the information into the function and use it there:

+   >> Put a name inside the function’s parentheses to act as a placeholder for the incoming information.
+   >> Inside the function, use that exact same name to work with the information that’s passed in.

For example, suppose you want to pass a person’s name into the `hello` function, and then use it in the `print()` statement. You could use any generic name for both, like this:

```
def hello(x):  # A Practice function
    """ A docstring describing the function """
    print('Hello ' + x)
```