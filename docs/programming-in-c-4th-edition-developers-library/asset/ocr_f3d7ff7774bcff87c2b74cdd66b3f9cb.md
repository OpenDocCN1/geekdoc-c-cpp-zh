# # Defining a Pointer Variable

But enough talk—it's time to see how pointers actually work. Suppose you define a variable called `count` as follows:

```
```
int count = 10;
```
```

You can define another variable, called `int_pointer`, that can be used to enable you to indirectly access the value of `count` by the declaration

```
```
int *int_pointer;
```
```

The asterisk defines to the C system that the variable `int_pointer` is of type _pointer to int_. This means that `int_pointer` is used in the program to indirectly access the value of one or more integer values.

You have seen how the `&` operator was used in the `scanf()` calls of previous programs. This unary operator, known as the _address operator_, is used to make a pointer to an object in C. So, if `x` is a variable of a particular type, the expression `&x` is a pointer to that variable. The expression `&x` can be assigned to any pointer variable, if desired, that has been declared to be a pointer to the same type as `x`.

Therefore, with the definitions of `count` and `int_pointer` as given, you can write a statement such as

```
```
int_pointer = &count;
```
```

to set up the indirect reference between `int_pointer` and `count`. The address operator has the effect of assigning to the variable `int_pointer`, not the value of `count`, but a _pointer_ to the variable `count`. The link that has been made between `int_pointer` and `count` is conceptualized in Figure 10.1. The directed line illustrates the idea that `int_pointer` does not directly contain the value of `count`, but a pointer to the variable `count`.

![](bbox=[0.281, 0.671, 0.75, 0.79])

Figure 10.1 Pointer to an integer.

To reference the contents of `count` through the pointer variable `int_pointer`, you use the _indirection operator_, which is the asterisk `*`. So, if `x` is defined as type `int`, the statement

```
```
x = *int_pointer;
```
```