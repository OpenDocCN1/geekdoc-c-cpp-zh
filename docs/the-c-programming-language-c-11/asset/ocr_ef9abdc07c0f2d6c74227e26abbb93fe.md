# 6.2 Types

Consider:

```
x = y+f(2);
```

For this to make sense in a C++ program, the names x, y, and f must be suitably declared. That is, the programmer must specify that entities named x, y, and f exist and that they are of types for which = (assignment), + (addition), and () (function call), respectively, are meaningful.

Every name (identifier) in a C++ program has a type associated with it. This type determines what operations can be applied to the name (that is, to the entity referred to by the name) and how such operations are interpreted. For example:

```
float x; // if x is a floating-point variable
int y = 7; // if y is an integer variable with the initial value 7
float f(int); // if f is a function taking an argument of type int and returning a floating-point number
```

These declarations would make the example meaningful. Because y is declared to be an int, it can be assigned to, used as an operand for +, etc. On the other hand, f is declared to be a function that takes an int as its argument, so it can be called given the integer 2.

This chapter presents fundamental types (§6.2.1) and declarations (§6.3). Its examples just demonstrate language features; they are not intended to do anything useful. More extensive and realistic examples are saved for later chapters. This chapter simply provides the most basic elements from which C++ programs are constructed. You must know these elements, plus the terminology and simple syntax that go with them, in order to complete a real project in C++ and especially to read code written by others. However, a thorough understanding of every detail mentioned in this chapter is not a requirement for understanding the following chapters. Consequently, you may prefer to skim through this chapter, observing the major concepts, and return later as the need for understanding more details arises.

# 6.2.1 Fundamental Types

C++ has a set of fundamental types corresponding to the most common basic storage units of a computer and the most common ways of using them to hold data:

+   §6.2.2 A Boolean type (bool)
+   §6.2.3 Character types (such as char and wchar_t)
+   §6.2.4 Integer types (such as int and long long)
+   §6.2.5 Floating-point types (such as double and long double)
+   §6.2.7 A type, void, used to signify the absence of information

From these types, we can construct other types using declarator operators:

+   §7.2 Pointer types (such as int*)
+   §7.3 Array types (such as char[])
+   §7.7 Reference types (such as double& and vector<int>&)

In addition, a user can define additional types:

+   §8.2 Data structures and classes (Chapter 16)
+   §8.4 Enumeration types for representing specific sets of values (enum and enum class)