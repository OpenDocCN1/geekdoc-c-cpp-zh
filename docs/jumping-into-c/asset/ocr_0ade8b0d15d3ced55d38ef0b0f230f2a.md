concept. For example, it's easy to understand the concept of “read input that the user typed” when you have a single function to do it. The supporting code that implements retrieving keypresses, converting them into electric signals, and reading them in to a variable—now that’s complicated! Isn’t it much nicer to read code that says:

```
int x;
cin >> x;
```

than reading code that implements all the details of the input? If you’re working on some code, and you’re finding it hard to grasp the big picture—maybe it’s time to write some functions just to help keep things organized.

By writing a function, you can focus just on what the function takes as input, and gives as output, rather than needing to remember the details of how it works all the time.

You might be thinking, “But don’t I need to know the details?” And it’s true, from time to time, you will want to know all the details—but when you do, you can just go look at the function because everything you need to know about the function is there, in one place. If you have all the details mixed in with the larger structure of the program, it becomes very hard to read.

For example, take a menu program that runs complex code when the user selects a menu item. The program should have functions for each of the menu choices. Each individual menu item can be understood by looking at its function, and the main input code also has a structure that is easy to understand quickly. The worst programs usually only have the required function, main, and fill it with pages of jumbled code. In fact, the next chapter, you’ll have an example of a program like this.

# Naming and overloading functions

Choosing good names for functions, variables and just about anything in your code is important—names help you understand what your code is doing. Function calls don’t show the implementation right in front of you, so it’s important that you choose a name that describes the important action of the function. Because the name is so important, sometimes you want to use the same name for more than one thing—for example, you might have a function that finds the area of a triangle, where the triangle is specified by three coordinates:

```
int computeTriangleArea (int x1, int y1, int x2, int y2, int x3, int y3);
```

But what if you want a second function to compute the area of a triangle area, this time by taking a width and a height of the triangle? You might want to use the name computeTriangleArea again since it really does describe what you are doing. But then when you have a conflict with, well, computeTriangleArea? Not in C++! C++ allows function overloading: you can use the same name for more than one function, as long as the functions all have different argument lists. So we can write:

```
int computeTriangleArea (int x1, int y1, int x2, int y2, int x3, int y3);
```

and

```
int computeTriangleArea (int width, int height);
```