
This causes the heap memory at A10000 to change, as shown in Table 7.1(b).

```
arr2[2] = 74;
```

This changes the heap memory at A10000, as shown in Table 7.1(c). This is what happens when the program executes this line:

- 1. Takes arr2's value as an address. In this example the value is A10000.
- 2. The index is 2, so sizeof(int) x 2 = 4 x 2 = 8 is added to A10000 and the new address is A10008.
- 3. This is at the left side of the assignment, the value at the address is changed to 74.

The following example creates an array whose length is determined by argc. The program uses strtol to convert the command line arguments (elements of argv) into integers. This is necessary because each element of argv is a string. Then, the program adds up the integers' values and prints the sum.

```
// CH07:malloc.c
// create an array whose size is specified at run time. The array's
// elements are the command line arguments. The program adds the
// elements and prints the sum.
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char * argv[])
{
    int * arr2;
    int iter;
    int sum = 0;
    if (argc < 2)
    {
        printf("Need to provide some integers.\n");
        return EXIT_FAILURE;
    }
    arr2 = malloc(argc * sizeof(int));
    if (arr2 == NULL)
    {
        printf("malloc fails.\n");
        return EXIT_FAILURE;
    }
    // iter starts at 1 because argv[0] is the program's name
    for (iter = 1; iter < argc; iter ++)
    {
        arr2[iter] = (int) strtol(argv[iter], NULL, 10); }
    printf("The sum of ");
    for (iter = 1; iter < argc; iter ++)
    {
        printf("%d ", arr2[iter]);
        sum += arr2[iter];
    }
    printf("is %d\n", sum);
    free (arr2);
    return EXIT_SUCCESS;
}
```

The program uses strtol to convert the strings into integers. Some books suggest using atoi but strtol is preferred for two reasons: (i) strtol is more general because it is not limited to decimal bases. For example, strtol can be used to convert binary numbers or hexadecimal (base 16) numbers. (ii) More important, strtol allows the calling program to check whether the conversion fails. The conversion fails when the string contains no number. In contrast, atoi provides no information on whether the conversion fails. Use gcc to convert the program into an executable file called malloc:

```
$ gcc -Wall -Wshadow malloc.c -o malloc
```

The following shows examples running this program. If an argument is not an integer ("hello" and "C" in the second example), then the value of that argument is zero.

```
$ ./malloc 5 8 -11 4 3 27
The sum of 5 8 -11 4 3 27 is 36.
$ ./malloc 7 9 hello 1 6 C 2 4 8
The sum of 7 9 0 1 6 0 2 4 8 is 37.
$ ./malloc 7 9 123hello 1 6 C 2 4 8
The sum of 7 9 123 1 6 0 2 4 8 is 160.
```

In the second example, "hello" and "C" are not valid numbers. Thus, strtol converts them to zeros. In the third example, "123hello" is converted to 123.

## 7.3 Functions that Return a Heap Address

A function may return the address of heap memory. For example,

```
1 int * f1(int n)
2 {
3   int * ptr;
4   ptr = malloc (n * sizeof(int));
5   return ptr;
6 }
7 void f2(void)
8 {
9   int * arr;
10  arr = f1(6);
11 // RL
12 arr[4] = 7;
13 free (arr);
14 }
```

Let's consider the call stack just before `f1` returns `ptr`:

| Symbol | Address | Value | Address | Value |
|---|---|---|---|---|
| n | 132 | 6 | | |
| ptr | 124 | A10000 | 10020 | ? |
| value address | 116 | A100 | 10016 | ? |
| return location | 108 | RL | 10012 | ? |
| arr | 100 | ? | 10008 | ? |
| | | | 10004 | ? |
| | | | 10000 | ? |

After `f1` returns, the address `A10000` is written to the value of `arr`. The allocated heap memory is still available because the program has not called `free` yet. The stack variable, `ptr`, declared on line 3, is destroyed when `f1` returns because `ptr` is on the stack. However, the allocated heap memory is available until it is freed. This is a fundamental difference between stack and heap memory. Heap memory is more flexible. The statement,

```
arr[4] = 7;
```

changes an element in the array. Now the stack and heap memory look as follows:

| Symbol | Address | Value | Address | Value |
|---|---|---|---|---|
| arr | 100 | A10000 | 10020 | ? |
| | | | 10016 | 7 |
| | | | 10012 | ? |
| | | | 10008 | ? |
| | | | 10004 | ? |
| | | | 10000 | ? |

Before `f2` finishes, it must call `free`. Otherwise, the program leaks memory. This example shows that memory allocated by `malloc` can be passed between functions. We have used `A10000` as the memory address returned by `malloc`. In a real computer, the address can change every time the program runs and the address will likely be a very large number.

Please notice the difference between this program and the program on page 40. The program on page 40 intends to return the address of a variable on the call stack. The program here returns the address in the heap memory.

## 7.4 Two-Dimensional Arrays in C

We have seen two-dimensional arrays already. In Section 6.3, `argv` is an array of strings. Each string is an array of characters. Thus, `argv` is a two-dimensional array. The strings may have different sizes. The characters in each string are stored contiguously, and the string pointers are stored contiguously. C programs may create a fixed-size two-dimensional array in the following way:

```
int arr2d[8][3]; // an array with 8 rows and 3 columns
arr2d[0][2] = 4; // assign 4 to the 3rd column of the 1st row
arr2d[3][1] = 6; // assign 6 to the 2nd column of the 4th row
```

A two-dimensional array is like a matrix. The elements are organized into rows and columns. In this example, the first dimension has eight rows and the indexes are between zero and seven (inclusively). The second dimension has three columns, the indexes are between zero and two. As explained earlier, the elements in an array occupy contiguous memory. Thus, arr2d[0][1] and arr2d[0][2] are adjacent to each other inside memory.

It is more complicated to create a two-dimensional array whose size is known only at run time. To create this array, we will allocate memory one dimension at a time. First, imagine a new type called one_d_array. A two-dimensional array would be an array of this new type one_d_array. To create this two-dimensional array, malloc is used:

```
one_d_array * arr2d;
arr2d = malloc(numrow * sizeof(one_d_array));
```

![](img/53ef1200f60fbd6d474acc5e9724d107_115_0.png)

This allocates the first dimension shown in Figure 7.1: arr2d[0], arr2d[1], ... This allocates space for arr2d[1] and each is a pointer. There is no space for the integers yet. It is necessary to allocate the memory for the second dimension (the columns) that can store integers. Each row is an array; thus, each element arr2d[1] is a pointer to integers, i.e., int *. Next, let's examine the type one_d_array. If each element's (e.g., arr2d[0]) type is int *, what is the type of one_d_array? It is int *. We can replace one_d_array by int * and the type of arr2d is int **. This is how to allocate the memory for the first dimension:

```
int * arr2d;
arr2d = malloc(numrow * sizeof(int *));
```

Please notice int * inside sizeof. After allocating the first dimension, we can allocate the memory for each row:

```
for (row = 0; row < NUMROW; row ++)
{
 arr2d[row] = malloc(NUMCOLUMN * sizeof( int)); }
// no * inside sizeof()
```

Please notice int inside sizeof. Later in the program, these arrays must be freed later in the program. Calling free must follow the reverse order of malloc.

```
for (row = 0; row < NUMROW; row ++)
{ free(arr2d[row]); }
free(arr2d); // must be after free(arr2d[row])
```

If we freed arr2d before freeing the individual rows, then attempting to free the rows would be an error. Thus, malloc and free are always in the reverse order: the memory allocated first is released later. This is an example using a two-dimensional array:

```
// CH07:twodarray.c
// purpose: show how to create a two-dimensional array. The size of
// the array is 8 rows x 3 columns
#include <stdio.h>
#include <stdlib.h>
#define NUMROW 8
#define NUMCOLUMN 3
int main(int argc, char * argv[])
{
	int ** arr2d;
	int row;
	// step 1: create an array of integer pointers
	arr2d = malloc(NUMROW * sizeof (int *));
	for (row = 0; row < NUMROW; row ++) {
		// step 2: for each row, create an integer array
		arr2d[row] = malloc(NUMCOLUMN * sizeof (int));
	}
	// now, the two-dimensional array can be used
	arr2d[4][1] = 6; // first index can be 0 to 7 (inclusive)
	arr2d[6][0] = 19; // second index can be 0 to 2 (inclusive)
	// memory must be released in the reverse order of malloc
	for (row = 0; row < NUMROW; row ++) {
		free (arr2d[row]); // release the memory for each row
	}
	free (arr2d); // release the array of integer pointers
	return EXIT_SUCCESS;
}
```

After creating the two-dimensional array, the elements can be used as integers (shown in lines 20 and 21). Before the program ends, the allocated memory must be freed, in the reverse order of allocations.

In the above example, it is worth noting that the allocated data for each row are not guaranteed to be allocated contiguously. That is, each row's malloc() is not guaranteed to be nearby in memory. In fact there is no guarantee that two malloc() calls return addresses that are ordered in any predictable way by memory address.

In many applications, it is desirable to allocate the underlying array data contiguously, which can improve caching performance as well. That is, all of the data for the 2D array are allocated as a 1D array of dimension NUMROW * NUMCOLUMN. Then we initialize each of the rows to point to the appropriate offset in a one-dimensional array. These offsets ensure that each row begins at a memory address where the previous row ended. The following shows how to make a slight revision to the previous example so it can accommodate contiguous data, organized in row-major order:
