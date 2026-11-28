A function can safely return a pointer to dynamically allocated storage that has not yet been deleted. In contrast, functions should not return pointers to local variables because the storage for such variables is automatically deallocated upon return. Consider the following function, which returns the address of a local array:

```
int *errSquares(int n)
{
    // Assume n is less than 100, use local array
    int array[100];

    // Fill the array with squares
    for (int k = 0; k < n; k++)
        array[k] = (k+1) * (k+1);

    // Return base address of local array
    return array;
}
```

A call such as

```
int * arr = errSquares(5);
```

will return the address of an array that has already been deallocated. Trying to access an element of such an array, as in

```
cout << arr[0];
```

will result in a reference to non-existent storage and cause an error.

> NOTE: Storage for a static local variable is not deallocated upon return, so a function returning a pointer to such a variable will not trigger the kind of error we are talking about here. Such a function, however, may cause other types of errors whose discussion is beyond the scope of this book.

# Checkpoint

10.9 Assuming array is an array of ints, which of the following program segments will display “True” and which will display “False”?

+   A) if (array < &array[1])
+       cout << "True";
+       else
+       cout << "False";
+   
+   B) if (&array[4] < &array[1])
+       cout << "True";
+       else
+       cout << "False";
+   
+   C) if (array != &array[2])
+       cout << "True";
+       else
+       cout << "False";
+   
+   D) if (array != &array[0])
+       cout << "True";
+       else
+       cout << "False";