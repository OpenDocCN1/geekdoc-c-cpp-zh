be overwritten with a new value. Finally, we learned that lines of code outside the main function aren't actually run and attempting to overwrite the value of a variable outside the main function results in a compilation error.

Now that we're gotten our first taste of variable creation, it's time to take this journey one step further and dive into functions.

# Coding with Functions

A function is a group of statements that execute in order to fulfill a specific task. Functions take zero or more parameters as input and return a single output value. Because values in C++ have data types, this return value must be specified when the function is declared or created. A function's name, parameters, and output type comprise its signature. Like variables, functions can be defined at the same location where they are declared, or they can be defined at another location.

Let's declare a new function. Just above the main function, add:

```
void Hello()
{
    cout << "Hello World!\n";
}
```

And replace the line cout << "Hello World!\n"; with:

```
Hello();
```

Running this program produces the same exact output as before. The only difference is that we are using the Hello function to print text to the screen, rather than using cout directly. Executing a function with its name followed by () is referred to as calling the function.

Our function Hello does not return a value, so we gave it a void return type. Functions can accept values as input (we call these parameters ) and return values as output. Let's create a function that takes input parameter values and returns an output value.