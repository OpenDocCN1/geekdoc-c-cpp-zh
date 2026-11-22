```
NSLog (@"*anIntPointer = %i", *anIntPointer);
return 0;
}
```

This results in

```
anInteger = 42
*anIntPointer = 42
```

As you can see, dereferencing the pointer (*anIntPointer) enables you to access the value store in the address of anInteger.

Another operator can also be used to deferrence a pointer. The arrow operator (–>) is used only with pointers to objects (as well as structs). I show you how to use the arrow operator, as well as explain more about pointers, in Chapter 5.

You will use pointers extensively when you start working with objects, and it will become a lot clearer as you work with pointers in this context. As you’ll find out, it won’t be particularly difficult to get the hang of it.

But if you were to study C, you would find that pointers are a significant part of the language, and you would discover something called pointer arithmetic. This, in part, comes from C’s roots as a system programming language. Most of you will never need to do pointer arithmetic, but just in case, you’re not on your own. C For Dummies, 2nd Edition, by Dan Gookin (published by John Wiley & Sons, Inc.) can offer some insight.

# Using Constants

Constants, as you might expect, are expressions that have a fixed value. You had some experience with them when you did the following:

```
int a = 5;
a = 5;
```

When you code a = 5, you are using a literal.

Literals are not just numbers, however. The following expression is called a string literal:

```
@"Hello World";
```