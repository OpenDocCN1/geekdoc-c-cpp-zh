# 278

Theory, Practice and Techniques in Programming with C++

```
myvar = 25;

    foo = &myvar;

    bar = myvar;
```

The values contained in each variable after the execution of this are shown in the following diagram:

![](bbox=[0.15, 0.24, 0.85, 0.35])

+   - First, we have assigned the value 25 to myvar (a variable whose address in memory we assumed to be 1776).
+   - The second statement assigns foo the address of myvar, which we have assumed to be 1776.
+   - Finally, the third statement, assigns the value contained in myvar to bar. This is a standard assignment operation, as already done many times in earlier chapters.

The main difference between the second and third statements is the appearance of the *address-of* operator (&).

The variable that stores the address of another variable (like foo in the previous example) is what in C++ is called a *pointer*. Pointers are a very powerful feature of the language that has many uses in lower level programming. A bit later, we will see how to declare and use pointers.

# ## Dereference operator (*)

A variable which stores the address of another variable is called a *pointer*. Pointers are said to “point to” the variable whose address they store.

An interesting property of pointers is that they can be used to access the variable they point to directly. This is done by preceding the pointer name with the *dereference operator* (*).* The operator itself can be read as “value pointed to by”.

Therefore, following with the values of the previous example, the following statement:

```
baz = *foo;
```