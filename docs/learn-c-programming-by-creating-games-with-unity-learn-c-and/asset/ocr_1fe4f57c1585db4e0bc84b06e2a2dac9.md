The name of the method is
The method takes two arguments (i.e., integer parameters).
The method returns the sum of the two parameters passed (the parameters are referred to as a and b within this method).

A method can be called using the () operator, as follows:

```
nameOfTheFunction1();
```

```
nameOfTheFunction2(value);
```

```
int test = nameOfTheFunction3(value);
```

In the previous code, a method is called with no parameter (line 1), or with a parameter (line 2). In the third example (line 3), a variable called test will be set with the value returned by the method

You may, and we will get to this later, have different methods in a class with the exact same name but that take different types of parameters. This is often referred as polymorphism, as the method literally takes different forms and can process information differently based on the information (e.g., type of data) provided.

# ## Accessing methods and access modifiers

As we have seen previously, in C# there are different types of access modifiers. These modifiers specify from where a method can be called and can be public (no restricted access), protected (access is limited to the containing class or types derived from this class), internal (access is limited to the current assembly), protected internal (we won’t use this access type in this book), and private (i.e., access is limited to the containing type).

# ## Common methods

In Unity, there are many methods available by default, and they are called built-in methods. Some of these functions are called when an event occurs. For example:

called at the start of the scene.