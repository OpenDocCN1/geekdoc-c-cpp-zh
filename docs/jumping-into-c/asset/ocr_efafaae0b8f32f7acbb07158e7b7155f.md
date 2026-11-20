is assigned to the memory pointed to by `p_right`, completing the swap:

![](bbox=[0.11, 0.13, 0.81, 0.23])

The ability to swap two variables like this isn't the main value of pointers, however; there is another C++ language feature that makes it easy to write this kind of swap function without having to get the full pointer of pointers, using references.

# References

Sometimes you need some of the features pointers provide, such as avoiding extra copies of large pieces of data, but don't need the full power of pointers. In these situations, you could use a **reference**. A reference is a variable that refers to another variable, sharing the same backing memory. References, however, are used just like regular variables. You can think of a reference as a stripped-down pointer, without needing to use special asterisk and ampersand syntax to use the referred-to value or when assigning to the reference. A reference, unlike a pointer, must always refer to valid memory. References are declared with the ampersand:

```
int &ref;
```

This declaration, however, is illegal because references must always be initialized. (A reference must always refer to a valid address.)

```
int x = 5;
int &ref = x; // notice that you do not need an ampersand before x!
```

You can visualize a reference the same way that you visualize a pointer; the difference is that when you use a reference, you get the value of the referenced memory rather than the address of that memory:

```
int x = 5;
int &ref = x;
```

![](bbox=[0.11, 0.68, 0.32, 0.77])

Here, the actual memory of the `ref` variable holds a pointer to the memory of the `x` variable. The compiler knows that when you write plain old `ref`, you want the actual value pointed to. In a sense, references are pointers with a reversed "default" behavior for what happens you write the name of the variable.

References can be used to pass structures into functions without having to pass the whole structure,