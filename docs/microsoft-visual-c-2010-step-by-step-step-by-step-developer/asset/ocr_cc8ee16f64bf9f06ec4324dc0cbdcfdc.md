Note The Math class contains methods for performing mathematical calculations and fields containing mathematical constants. The Math.PI field contains the value 3.14159265358979323846, which is an approximation of the value of pi.

The body of a class contains ordinary methods (such as Area) and fields (such as radius)—remember that variables in a class are called fields. You've already seen how to declare variables in Chapter 2, "Working with Variables, Operators, and Expressions," and how to write methods in Chapter 3, "Writing Methods and Applying Scope," so there's almost no new syntax here.

You can use the Circle class in a similar manner to using the other types that you have already met; you create a variable specifying Circle as its type, and then you initialize the variable with some valid data. Here is an example:

```
Circle c;        // Create a Circle variable
c = new Circle(); // Initialize it
```

A point worth highlighting in this code is the use of the new keyword. Previously, when you initialized a variable such as an int or a float, you simply assigned it a value:

```
int i;
i = 42;
```

You cannot do the same with variables of class types. One reason for this is that C# just doesn't provide the syntax for assigning literal class values to variables. You cannot write a statement such as this:

```
Circle c;
c = 42;
```

After all, what is the Circle equivalent of 42? Another reason concerns the way in which memory for variables of class types is allocated and managed by the runtime—this is discussed further in Chapter 8, "Understanding Values and References." For now, just accept that the new keyword creates a new instance of a class, more commonly called an object.

You can, however, directly assign an instance of a class to another variable of the same type, like this:

```
Circle c;
c = new Circle();
Circle d;
d = c;
```

However, this is not as straightforward as it first appears, for reasons that that are described in Chapter 8.