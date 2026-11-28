Return type A function can send a value back to the program module that called it. The return type is the data type of the value being sent back.

Figure 6-2 shows the definition of a simple function with the various parts labeled. Notice that the function’s return type is actually listed first.

# Figure 6-2

![](bbox=[0.28, 0.22, 0.7, 0.36])

The line in the definition that reads int main () is called the function header.

# Void Functions

You already know that a function can return a value. The main function in all of the programs you have seen in this book is declared to return an int value to the operating system. The return 0; statement causes the value 0 to be returned when the main function finishes executing.

It isn’t necessary for all functions to return a value, however. Some functions simply perform one or more statements and then return. In C++ these are called void functions. The displayMessage function shown here is an example:

```
void displayMessage()
{
   cout << "Hello from the function displayMessage.\n";
}
```

The function’s name is displayMessage. This name is descriptive, as function names should be. It gives an indication of what the function does. It displays a message. Notice the function’s return type is void. This means the function does not send back a value when it has finished executing and returns to the part of the program that invoked it. Because no value is being sent back, no return statement is required. When the statements in the function have finished executing and the right brace that ends the function is encountered, the program automatically returns.

# Calling a Function

A function is executed when it is called. Function main is called automatically when a program starts, but all other functions must be executed by function call statements. When a function is called, the program branches to that function and executes the statements in its body. Let’s look at Program 6-1, which contains two functions: main and displayMessage.