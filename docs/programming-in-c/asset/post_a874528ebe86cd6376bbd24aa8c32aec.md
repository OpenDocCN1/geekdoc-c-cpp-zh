
int m[5];
m[0] = 10;
m[4] = 20;
for(i=1;i<4;i++)
{
    m[i] = 0;
}
printf("the elements of the array follow \n");
for(i=0;i<5;i++)
{
    printf("%d\n",m[i]);
}
}

In the above program, we assign the values for 0th element and 4th element directly as 10 and 20 respectively. The values of the other elements (1st, 2nd and 3rd) are assigned as zero in the for loop.

```
The output of the program is given below:
the elements of the array follow
10
0
0
0
20
```

In the next example, we show the program again but rather than assigning values to the first and last elements of the array directly as in the above program, we initialize them explicitly by subscript, using designated initializers.

```
// Example 8.9
#include<stdio.h>
int main()
{
    int i;
    int m[5]=
    { [0]=10, // initialize elements with designated
      initializers
      [4]=20
    };
    printf("The elements of the array follow \n");
    for(i=0;i<5;i++)
    printf("%d\n",m[i]);
}
```

The result of the program follows
The elements of the array follow
10
0
0
0
20

Look at the above program carefully. We assign values to the array elements explicitly using designated initializers [0] and [4]. Note, there is no comma after the last assignment. The initialization is carried out within braces and the closing brace is followed by a semicolon. Any element which is not explicitly initialized is implicitly initialized to zero. This type of syntax was not allowed in earlier versions of C90.

The designated initializers are supported for user defined data types, such as arrays, structures, and unions. A designated initializer, or designator, points to a particular element to be initialized. A designator list is a comma-separated list of one or more designators. A designator list followed by an equal sign constitutes a designation.

Designated initializers allow for the following flexibility:

- Elements within a user defined data type can be initialized in any order.
- The initializer list can omit elements that are declared anywhere in the data type. Elements that are omitted are initialized as if they are static objects: arithmetic types are initialized to 0; pointers are initialized to NULL.

## VARIABLE LENGTH ARRAY

In C99, arrays are of constant and predetermined size. Suppose we do not know an array size at compilation time then how to handle this situation without using dynamic memory allocation? C99 allows us to handle array of unknown size by using variable length array. A variable length array is that whose length or size is defined at execution time. The following example shows a method of using variable length arrays. In the example we are declaring an array called printarray which takes as arguments an integer for size of the array and another integer array. We get arraysize at run time. In the for loop we generate the values for array elements as square of the array index i for the sake of simplicity. We could have obtained different values through scanf function for the for loop, if needed. Then we call the function printarray and pass the array size and all the elements of the array. See the simplicity of the statement

printarray (arraysize, array);
Values of array elements are printed in the called function.

```
// Example 8.10
#include<stdio.h>
int main ()
{
void printarray(int size, int arr[size]);
int i, arraysize;
printf("enter size of array ");
scanf("%d",&arraysize);
int array[arraysize]; // declare variable length array
printf("\nsize of (array) array size of %d bytes\n", sizeof(array));
for(i=0; i<arraysize; i++)
{
 array[i]=i*i;
}
printf("\n one-dimensional Array\n");
printarray(arraysize, array);
}

void printarray (int size, int array[size])
{
 int i;
 for( i=0; i<size; i++)
 {
 printf("array[%d]=%d\n",i,array[i]);
 }
}
```

Result of Program
enter size of array 6
size of (array) array size of 24 bytes
one-dimensional Array
array[0]=0
array[1]=1
array[2]=4
array[3]=9
array[4]=16
array[5]=25

## CASE STUDY: Binary Search

There are a number of search methods. We have already discussed linear search in chapter 7. Here we look at Binary search. An important pre-condition for binary search is that the data is ordered or arranged in ascending or descending order in an array, like names are arranged alphabetically in a telephone directory.

Let us now study the algorithm for binary search to understand the concept. We will assume that the array of numbers is arranged in increasing order.

```
Algorithm for Binary Search(a[n], x, left, right)
{
 int a[n]; /* subscript of left most element will be 0 and
 right most n-1 */
 left = 0
 right = n-1
 found = false;
 while (left < right)
 {
 mid = (left + right)/2;
 if (a[mid] == x) found = true;
 else
 if (a[mid] < x) left = mid + 1;
 else right = (mid-1);
 }
 if (found) print ("found"); else print ("Not found");
}
```

A program implementing binary search algorithm is given below:

```
/* Example 8.11 */
/* Binary search- The numbers are ordered*/
#include <stdio.h>
#define UPPER 5
#define TRUE 1
#define FALSE 0
int main ()
{
int left =0, mid=0, right=UPPER, found=FALSE;
int x;
int a [] = {10, 20, 30, 40, 50, 60};
printf("ENTER THE NUMBER TO SEARCH\n");
scanf("%d", &x);
while ((left <= right) && (!found))
{
mid = (left+right)/2;
if (a[mid]==x) found = TRUE;
else
if (a[mid] < x)
left = (mid +1);
else
right = (mid-1);
}
if (found)
printf("found the number %d in position %d\n", x, mid+1);
else
printf("NOT found the number %d", x);
}
```

Result of program when searched for a number in the array

```
ENTER THE NUMBER TO SEARCH
60
found the number 60 in position 6
```

Result of program when searched for a number NOT in the array
ENTER THE NUMBER TO SEARCH
25
NOT found the number 25

Try to understand how the program functions. It implements the algorithm truthfully.

## SUMMARY

Arrays are user defined data types, which contain more than one element of the same type. In C, the array subscript starts at 0 and ends at n-1 for an array of size n. Arrays can be declared as single-dimensional or multi-dimensional. The type of an array such as, **int**, **float** or **char** must be declared before their use. The initial values of array elements can also be defined. The array elements are stored in memory contiguously. The address of the first element of an array a is &a[0]. Multi-dimensional arrays and operations using them were also discussed. A two-dimensional array is considered to be in the form of rows and columns. The right square bracket gives the number of columns, and the left square bracket indicates the number of rows. We developed programs for finding transpose of a matrix, printing upper triangular matrix and matrix multiplication. In this chapter we also discussed two new concepts introduced in C99 namely; variable length arrays and designated array initializers. The algorithm for binary search was discussed as a case study.

## REVIEW QUESTIONS

- 1. Say true or false:
- (a) An array can contain both floating point numbers and integers.
- (b) In an integer array can contain int, char and long.
- (c) In C, the first element of an array always has a subscript of [0].
- (d) Arrays help in simplifying the declaration of a number of variables of the same type.
- (e) The elements of an array are stored at random locations in memory.
- (f) &s1[10] is the address of the 11th element of array variable s1.
- (g) A 4-dimensional array will contain four pairs of square brackets after the variable name.
- (h) In a linear search n comparisons are to be made for searching a value in an array of elements of size n.
- (i) In C array index starts with1.
- (j) A binary search takes log n comparisons.
- (k) A binary search calls for ordered arrays.
- (l) The *if (flag)* means whether *flag = 1*
- (m) It is not easy to solve a search problem without using arrays.
- (n) Dynamic initializers can assign values to selected array elements directly.
- (o) Variable length arrays facilitate declaring array size at run time.

- 2. Another algorithm for binary search is given below.
- Step 1: left = 0 right = n – 1
- Step 2: While (left < right )
- { mid = (left + right)/2
- if (a[mid] < x)
