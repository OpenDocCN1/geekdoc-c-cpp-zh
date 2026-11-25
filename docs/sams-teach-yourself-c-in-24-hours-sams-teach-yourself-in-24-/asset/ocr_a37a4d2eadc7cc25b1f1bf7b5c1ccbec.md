> An important thing to remember about multiline comments is that they do not nest inside each other. If you use one /* to start a comment and then use another / * a few lines later, the first /* mark encountered by the compiler will end all multiline comments. The second * / mark will result in a compiler error. Most C++ programming editors display comments in a different color to make clear where they begin and end.

The next project that you create includes both kinds of comments. Write lots of comments in your programs. The more time spent writing comments that explain what's going on in code, the easier that code is to work on weeks, months or even years later.

# Functions

The main() function is unusual among C++ functions because it's called automatically when a program begins.

A program is executed line by line in source code, beginning with the start of main(). When a function is called, the program branches off to execute the function. After the function has done its work, it returns control to the line where the function was called. Functions may or may not return a value, with the exception of main(), which always returns an integer.

Functions consist of a header and a body. The header consists of three things:

+   - The type of data the function returns
+   - The function's name
+   - The parameters received by the function

The function's name is a short identifier that describes its purpose.

When a function does not return a value, it uses data type void, which means the same thing as nothing.

Arguments are data sent to the function that control what it does. These arguments are received by the function as parameters. A function can have zero, one, or more parameters. The next program that you create has a function called add() that adds two numbers together. Here's how it is declared:

```
int add(int x, int y)
{
    // body of function goes here
}
```