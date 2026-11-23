# How to Use a Dynamic Array

+   Define a pointer type: Define a type for pointers to variables of the same type as the elements of the array. For example, if the dynamic array is an array of `double`, you might use the following:
+   
+   `typedef double* DoubleArrayPtr;`

+   Declare a pointer variable: Declare a pointer variable of this defined type. The pointer variable will point to the dynamic array in memory and will serve as the name of the dynamic array.
+   
+   `DoubleArrayPtr a;`

+   Call new: Create a dynamic array using the `new` operator:
+   
+   `a = new double[array_size];`

The size of the dynamic array is given in square brackets as in the example above. The size can be given using an `int` variable or other `int` expression. In the example above, `array_size` can be a variable of type `int` whose value is determined while the program is running.

+   Use like an ordinary array: The pointer variable, such as `a`, is used just like an ordinary array. For example, the indexed variables are written in the usual way: `a[0]`, `a[1]`, and so forth. The pointer variable should not have any other pointer value assigned to it, but should be used like an array variable.

+   Call `delete[]`: When your program is finished with the dynamic variable, use `delete` and empty square brackets along with the pointer variable to eliminate the dynamic array and return the storage that it occupies to the freestore for reuse. For example:
+   
+   `delete [] a;`

Dynamic arrays are created using `new` and a pointer variable. When your program is finished using a dynamic array, you should return the array memory to the freestore with a call to `delete`. Other than that, a dynamic array can be used just like any other array.

# SELF-TEST EXERCISES

+   9. Write a type definition for pointer variables that will be used to point to dynamic arrays. The array elements are to be of type `char`. Call the type `CharArray`.