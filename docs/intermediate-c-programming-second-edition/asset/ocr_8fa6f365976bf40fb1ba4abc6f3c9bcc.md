```
int arr[5];
```

This line of code creates an array of 5 elements; each element is an integer. The elements have not been initialized so the values are garbage. The following example shows how to write to the array elements.

```
arr[0] = 6; // assign 6 to the first element, index starts from 0
arr[1] = -11; // assign -11 to the second element
arr[2] = 9; // assign 9 to the third element
```

An array's indexes always start from zero, not one. We can illustrate this by explaining the specific meaning of the last line. This line does three things:

+   1. Interprets `arr`'s value as a pointer and it's value is the address of the first element (i.e., `arr` is equivalent to `&arr[0]`).
+   2. Finds the address of two elements after the address of the first element to get a new address. For `arr[2]`, the value 2 is used inside `[]`. The value is called the address offset. Page 16 says, address of `arr[2]` = address of `arr[0]` + 2 × size of each element.
+   3. Modifies the value at that address to 9.

Next, consider the following example:

```
int c; // create an integer variable called c
c = arr[1]; // read the value of the second element and assign it to c
```

The second line does four things:

+   1. Interprets `arr`'s value as a pointer whose value is the address of the first element.
+   2. Finds the address of one element after that address to get a new address. Here, the value 1 is the address offset.
+   3. Reads the value at that address and it is -11.
+   4. Writes -11 to c's value.

If `arr` is a function's argument, the function can access the entire array's elements (for both reading and writing). We can use a pointer type as the argument for the array. The following example adds the elements in an array:

```
1 int sumarr(int *intarr, int len)
2 {
3   int ind;
4   int sum2 = 0; // remember to initialize to zero
5   for (ind = 0; ind < len; ind ++)
6   {
7     sum2 += intarr[ind];
8   }
9   return sum2;
10 }
11 void f(void)
12 {
13   int sum = 0;
14   int arr[5];
15   arr[0] = 4;
```