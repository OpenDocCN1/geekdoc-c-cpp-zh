
the character variable in the calling function will point to the same location. Thus, both in the calling function and in the called function, the variable is accessible, although under different names. Any modification made to the character variable either in the calling function or the called function affects both.

While calling by reference, we have to pass the address of the variable. If the variable is declared by value such as int a, then we have to pass &a. If it was declared as a pointer to say, an integer such as int *ip, then ip has to be passed.

## FUNCTION 'RETURN BY REFERENCE'

So far we have seen functions returning only a value, irrespective of whether they were called by value or by reference. Functions can also return reference or pointers.

Whenever a function is to return a pointer, this has to be indicated by the following:

## Function Declaration

Declare the function as returning pointers. For instance,

```
int * fun1() ;
char * fun2() ;
float * fun3 (int a, float * b, char * c ) ;
```

The difference is the insertion of pointer(*) between the return data type and the function name.

## Function Declarator

This will be in the same format as the prototype or function declaration. For instance,

```
float * fun3 (int a, float * b, char * c)
```

to match the third function declaration in above example.

## Function Call

We may call

```
fun3 (x, &y, z);
```

Here, x is a variable and &y is an address. Although z looks like a value, it is in fact a reference to character, since prototype has the declaration char * c.

## Return Statements

The program will obviously return an address or pointer.

## CASE STUDY: Finding the Greatest Number in an Array

The example below explains the concept of a function returning a pointer.

```
/* Example E12x3 to find the greatest number in an array*/
#include <stdio.h>
```

```
int main()
{
 int array[]= {8, 45, 5, 131, 2};
 int size=5, * max;
 int * fung(int *p1, int size);/*function returns pointer to
 int*/
 max= fung(&array[0], size); /*max is a pointer*/
 printf("%d\n", *max);
 }
```

```
int * fung(int *p2, int size)
{
 int i, j, maxp=0;
 for (j=0; j<size; j++)
 {
 if (*(p2+j) > maxp)
 {
 maxp=*(p2+j);
 i=j;
 }
 }
 return (p2+i); /*pointer returned*/
 }
```

| Result of program |
|---|
| 131 |

The called function returns the address of the greatest number in the array. Look at the function declaration. The function returning a pointer is indicated by the following (a starmark between the return data type and function name).
int * fung(...)
The address of array [0] is received by fung() and stored in *p2. In other words, p2 points to the 0th location of the array.

## Pointer Notations for Arrays

At this point we must note another way of representing the elements of the array.
The address of the 0th element is stored at the location p2 or address p2 +0. The element with a subscript 1 of the array will be at one location above or at p2 + 1. Thus the address of the nth element of this array *p2 will be at address p2 + n. If we know the value of the pointer variable, i.e., the address of the pointer, then it would be easy to express its value. The value of the integer stored at the nth location can be represented as * (p2 + n) just as the value at address (p2+0) is *(p2 + 0) or *p2. This notation is, therefore, quite handy.

The if statement compares maxp with *(p2 + j) or p2 [j] or array [j]. You will easily understand the logic of getting the maximum or greatest number in * (p2 + j). At the end of the iterations, * (p2 + j) which is stored at location p2 + j contains the maximum value in the array, and therefore we are returning an address or reference to the called function. In this example (p2 + 3) is the address of the greatest number in the array. After return from the function, max gets the value of p2 + j. In the printf *max which is the value stored in max is printed. We have already defined max as a pointer to an integer in the main function. Thus, the function fung returns the address of a value or a pointer, and by returning the address, the value is retrieved automatically by the main function.

## ARRAYS AND POINTERS

Example E12x3 involved arrays and pointers. Use of a pointer made the passing of an array to a function a simple task. We define array as an integer. However, in order to pass an address, the prototype was defined with a pointer argument int * p1. This means an address will be passed to the function while calling it. No distinction was made between a simple integer variable and an integer array. int * p1 can be a single valued integer or an array. This is possible because arrays are stored contiguously in memory. If the address of the 0th element is known, and the data type is known, it would not be difficult to calculate the address of any element in the array. Therefore, it is enough if the address of the 0th element is passed to a function. *p1 refers to the address of a variable or to the 0th element of an array. Note the flexibility of arrays in "C" and how intelligently the language uses pointers.

While calling a function, the address has to be passed, and this is achieved in the above example by passing & array[0].

In the called program *p2 is treated as an array without any additional efforts. By adding the index to p2 we get the address of the various elements in the array. Getting value is achieved by placing * before the address. Let us look at another example using arrays and pointers, as given below:

```
/*Example E12x4 passing an array of integers to function -
method2*/
#include<stdio.h>
int main()
{
int array[]={10, 20, 30, 40, 50};
int *a;
void pass(int *a, int k);
a=array[0];
pass(a, 4);
}
void pass(int *b, int j)
{
int k=0;
while (k <= j)
{
(*b)=(*b)/2;
printf("value %d @ address %d\n", *b, b);
k++;
b++;
}
}
```

```
Result of program
value 5 @ address 8694
value 10 @ address 8696
value 15 @ address 8698
value 20 @ address 8700
value 25 @ address 8702
```

Here, *a has been declared as a pointer to integer. The variable a has been assigned the address of the 0th element of the array. Now the function call is made using pass (a, 4): Again a is the address of the variable array [0].

In function pass, b received the address of a, and the next element of the array is accessed each time by incrementing the address b. Note that the values of the elements in the array are divided by 2 in the called function. As we become familiar with pointers we can write programs very easily.

## Pointer Notation for Multi-dimensional Arrays

We may represent a two-dimensional array conventionally as a[i][j].

The elements of a two-dimensional array of size 3x3 can be represented symbolically as given below:

| a00 | a01 | a02 |
| --- | --- | --- |
| a10 | a11 | a12 |
| a20 | a21 | a22 |

We can then visualize this as an array of arrays. Do not get puzzled. Each row is an array, and we have three such arrays. Thus, a two-dimensional array can be considered as an array of one-dimensional arrays. Therefore, we can expect the following type of memory allocation by the system:

```
0   1   2   0   1   2   0   1   2
a[0][0]      a[1][0]      a[2][0]
```

This means all the elements of the 0th row are stored contiguously. a[0][0] is stored first, followed by all elements of the 0th row. Next, the first row starts with the first element a[1][0]. At the end of the first row, the second row starts with a[2][0]. Try to visualize how the elements of a two-dimensional array are stored contiguously.

You know that
a[i] = *(a+i)
where a + i is the address of the element.

You also know that
a[0] = *a and its address is stored in location a.

You can now transform a two dimensional array into this convenient form.

You can visualize **b[0], **b[1] and **b[2] to represent the values of row first elements which are stored at locations *b[0], *b[1] and *b[2] as given below:

| Address | 0 | 1 | 2 | 0 | 1 | 2 | 0 | 1 | 2 |
|---|---|---|---|---|---|---|---|---|---|
| Address | *b[0] | | | *b[1] | | | *b[2] | | |

** indicates pointer to pointer. This is acceptable since the row pointers in turn point to column pointers. If you assume the first row elements as pointers, then the addresses of elements of the two-dimensional arrays can be addressed by simple arithmetic.

*b points to the value in the one-dimensional array. Then **b refers to the value in the two-dimensional array. All elements of the two dimensional array are stored contiguously. From the storage pattern we declare the following:

**b refers to the value of the 0th row of a two-dimensional array. Naturally, the address of the 0th row will be *b.

**(*b+1) refers to the value of the 0th element in the 1st row. Its address will be *(b+1)

In general the 0th element in ith row contains the value **(b+i) and its address is *(b+i).

We have only talked about the 0th element in each row, i.e., where the row starts conceptually. How do we address the other elements? You know that an element b[i][j] is the jth element in the i-th row.

We know the address of the 0th element. It is * (b+i). Therefore, the address of the jth element in ith row will be *( * (b+i) + j). Note, j is the offset. Therefore, the value at this location can be expressed as * ( * ( b + i ) + j ). We have just added a star outside the address.

Now address the 2nd element in the 2nd row will be
(*(b + 2) + 2)
Its value will be
* ( * ( b + 2 ) + 2 )
What will be the address of the 0th element in the second row
(*(b + 2))
What will the value be?
*( * ( b + 2 ))

Note the parentheses and *. To understand this clearly, execute the following program.

```
/*Example 12x5- to understand pointers to 2 dimensional array*/
#include<stdio.h>
int main()
{
int i,j;
int a[3][3];
printf("Enter the values of 3x3 matrix\n");
for (i=0; i<=2; i++)
for(j=0; j<=2; j++)
scanf("%d", (*(a+i)+j));
for (i=0; i<=2; i++)
{
for (j=0; j<=2; j++)
{
printf("address=%d\n", (*(a+i)+j));
printf("value=%d\n", *(*(a+i)+j));
}
}
