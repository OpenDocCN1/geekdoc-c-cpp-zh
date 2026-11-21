evaluates to true; otherwise, it evaluates to false. The preceding code attempts to cast the reference to the object variable o only if it knows that the cast will succeed.

# The as Operator

The as operator fulfills a similar role to is but in a slightly truncated manner. You use the as operator like this:

```
WrappedInt w1 = new WrappedInt();
...
object o = w1;
WrappedInt temp = o as WrappedInt;
if (temp != null)
... // Cast was successful
```

Like the is operator, the as operator takes an object and a type as its operands. The runtime attempts to cast the object to the specified type. If the cast is successful, the result is returned, and, in this example, it is assigned to the WrappedInt variable temp. If the cast is unsuccessful, the as operator evaluates to the null value and assigns that to temp instead.

There is a little more to the is and as operators than described here, and you will meet them again in Chapter 12.

# Pointers and Unsafe Code

This section is purely for your information and is aimed at developers who are familiar with C or C++. If you are new to programming, feel free to skip this section!

If you have already written programs in languages such as C or C++, much of the discussion in this chapter concerning object references might be familiar. Although neither C nor C++ has explicit reference types, both languages have a construct that provides similar functionality—pointers.

A pointer is a variable that holds the address of, or a reference to, an item in memory (on the heap or on the stack). A special syntax is used to identify a variable as a pointer. For example, the following statement declares the variable pi as a pointer to an integer:

```
int *pi;
```

Although the variable pi is declared as a pointer, it does not actually point anywhere until you initialize it. For example, to use pi to point to the integer variable i, you can use the following statements and the address operator (&), which returns the address of a variable:

```
int *pi;
int i = 99;
pi = &i;
```