# Types and Declarations

# Chapter 6

# 6.2 Types

Consider:

```
x = y+f(2);
```

For this to make sense in a C++ program, the names x, y, and f must be suitably declared. That is, the programmer must specify that entities named x, y, and f exist and that they are of types for which = (assignment), + (addition), and () (function call), respectively, are meaningful.

Every name (identifier) in a C++ program has a type associated with it. This type determines what operations can be applied to the name (that is, to the entity referred to by the name) and how such operations are interpreted. For example:

```
float x;
```

// x is a floating-point var iable

```
int y = 7;
```

// y is an integer var iable with the initial value 7

```
float f(int);
```

// f is a function taking an argument of type int and returning a floating-point number These declarations would make the example meaningful. Because y is declared to be an int, it can be assigned to, used as an operand for +, etc. On the other hand, f is declared to be a function that takes an int as its argument, so it can be called given the interger 2.