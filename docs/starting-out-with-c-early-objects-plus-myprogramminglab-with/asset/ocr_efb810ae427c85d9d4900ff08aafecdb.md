# Program 10-13 (continued)

```
// Display the contents of the non-const array
displayValues(array2, SIZE);
return 0;
}
//***************************************************************
// The displayValues function uses a pointer to *
// parameter to display the contents of an array. *
//***************************************************************
void displayValues(const int *numbers, int size)
{
    // Display all the values
    for (int count = 0; count < size; count++)
    {
        cout << *(numbers + count) << " ";
    }
    cout << endl;
}
```

# Program Output

```
1 2 3 4 5 6
2 4 6 8 10 12
```

> NOTE: When writing a function that uses a pointer parameter, and the function is not intended to change the data the parameter points to, it is always a good idea to make the parameter a pointer to const. Not only will this protect you from writing code in the function that accidentally changes the argument, but the function will be able to accept the addresses of both constant and non-constant arguments.

# Constant Pointers

In the previous section we discussed pointers to const. That is, pointers that point to const data. You can also use the const key word to define a constant pointer. Here is the difference between a pointer to const and a const pointer:

+   * A pointer to const points to a constant item. The data that the pointer points to cannot change, but the pointer itself can change.
+   * With a const pointer, it is the pointer itself that is constant. Once the pointer is initialized with an address, it cannot point to anything else.

The following code shows an example of a const pointer.

```
int value = 22;
int * const ptr = &value;
```

Notice in the definition of ptr the word const appears after the asterisk. This means that ptr is a const pointer. This is illustrated in Figure 10-7. In the code, ptr is initialized with the address of the value variable. Because ptr is a constant pointer, a compiler error will