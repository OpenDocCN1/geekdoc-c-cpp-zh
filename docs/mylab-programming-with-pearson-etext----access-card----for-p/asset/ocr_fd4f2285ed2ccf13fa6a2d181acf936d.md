# SELF-TEST EXERCISES

13. Write a function definition for a function called one_more, which has a formal parameter for an array of integers and increases the value of each array element by one. Add any other formal parameters that are needed.

14. Consider the following function definition:

```
void too2(int a[ ], int how_many)
{
    for (int index = 0; index < how_many; index++)
    a[index] = 2;
}
```

Which of the following are acceptable function calls?

+   int my_array[29];
+   too2(my_array, 29);
+   too2(my_array, 10);
+   too2(my_array, 55);
+   "Hey too2. Please, come over here."
+   int your_array[100];
+   too2(your_array, 100);
+   too2(my_array[3], 29);

15. Insert const before any of the following array parameters that can be changed to constant array parameters:

```
void output(double a[], int size);
//Precondition: a[0] through a[size - 1] have values.
//Postcondition: a[0] through a[size - 1] have been
//written out.
```

```
void drop_odd(int a[ ], int size);
//Precondition: a[0] through a[size - 1] have values.
//Postcondition: All odd numbers in a[0] through
//a[size - 1] have been changed to 0.
```

16. Write a function named out_of_order that takes as parameters an array of doubles and an int parameter named size and returns a value of type int. This function will test this array for being out of order, meaning that the array violates the following condition:

```
a[0] <= a[1] <= a[2] <= ...
```

The function returns -1 if the elements are not out of order; otherwise, it will return the index of the first element of the array that is out of order. For example, consider the declaration