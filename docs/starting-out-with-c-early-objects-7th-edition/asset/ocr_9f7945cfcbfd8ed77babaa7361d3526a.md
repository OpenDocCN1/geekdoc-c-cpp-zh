# Figure 10-8

![](bbox=[0.15, 0.1, 0.45, 0.25])

In the code, ptr is initialized with the address of
value. Because ptr is a const pointer, we cannot
write code that makes ptr point to anything else.
Because ptr is a pointer to const, we cannot use
it to change the contents of value. The following
code shows one more example of a const pointer
to a const. This is another version of the
displayValues function in Program 10-13:

```
void displayValues(const int * const numbers, int size)
{
    // Display all the values.
    for (int count = 0; count < size; count++)
        cout << numbers[count] << endl;
}
```

In this code, the parameter numbers is a const
pointer to a const int. Although we can call the
function with different arguments, the function
itself cannot change what numbers points to, and it
cannot use numbers to change the contents of an
argument.

# 10.9 Focus on Software Engineering:
Dynamic Memory Allocation

CONCEPT: Variables may be created and
destroyed while a program is running.