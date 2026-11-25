```
34:     theRect.SetLength(20);
35:     theRect.SetWidth(10);
36:
37:     std::cout << "theRect.Length is " << theRect.GetLength()
38:         << " feet long\n";
39:     std::cout << "theRect.Width is " << theRect.GetWidth()
40:         << " feet wide.\n";
41:
42:     return 0;
43: }
```

When you run the program, the following is displayed:

```
theRect is 10 feet long
theRect is 5 feet wide
theRect is 20 feet long
theRect is 10 feet wide
```

The SetLength() and GetLength() accessor functions explicitly use the this pointer to access the member variables of the Rectangle object. The SetWidth and GetWidth accessors do not. There is no difference in their behavior, although the function without the this pointer may be easier to read.

> If that's all there were to the this pointer, there would be little point in bothering you with it. But because this is a pointer, it stores the memory address of an object and can be a powerful tool.
> 
> You'll see a practical use for the this pointer later in the book, when operator overloading is discussed in Hour 15, "Using Operator Overloading."
> 
> You don't have to worry about creating or deleting the this pointer. The compiler takes care of that.

# Stray or Dangling Pointers

A source of bugs that are nasty and difficult to find is stray pointers. A stray pointer is created when you call delete on a pointer—thereby freeing the memory that it points to—and then try to use that pointer again without reassigning it.

It is as though the Acme Mail Order company moved away and you still pressed the speed-dial button on your phone. It is possible that nothing terrible happens—a telephone rings in a deserted warehouse. Another possibility is that the telephone number has been reassigned to someone who works the night shift and you just woke them up!

Take care not to use a pointer after you have called delete on it. The pointer still points to the old area of memory, but the compiler is free to put other data there;