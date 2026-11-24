Notice how similar this code is to the main module of our functional decomposition. It contains two function calls—one to a function named Print2Lines and another to a function named Print4Lines. Both of these functions have empty argument lists.

The following code should look familiar to you, but look carefully at the function heading.

```
void Print2Lines()
{
    cout << "**********" << endl;
    cout << "**********" << endl;
}
// Function heading
```

This segment is a function definition. A function definition is the code that extends from the function heading to the end of the block that is the body of the function. The function heading begins with the word void, signaling to the compiler that this is not a value-returning function. The body of the function executes some ordinary statements and does not contain a return statement.

Now look again at the function heading. Just like any other identifier in C++, the name of a function cannot include blanks, even though our paper-and-pencil module names do. Following the function name is an empty parameter list—that is, there is nothing between the parentheses. Later we will see what goes inside the parentheses if a function uses arguments.

Now let's put main and the other two functions together to form a complete program.

![](bbox=[0.195, 0.495, 0.955, 0.955])