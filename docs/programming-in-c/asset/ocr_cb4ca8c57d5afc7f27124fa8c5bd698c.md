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

# Pointer Notations for Arrays

At this point we must note another way of representing the elements of the array.
The address of the 0th element is stored at the location p2 or address p2 +0. The element with a subscript 1 of the array will be at one location above or at p2 + 1. Thus the address of the nth element of this array *p2 will be at address p2 + n. If we know the value of the pointer variable, i.e., the address of the pointer, then it would be easy to express its value. The value of the integer stored at the nth location can be represented as * (p2 + n) just as the value at address (p2+0) is *(p2 + 0) or *p2. This notation is, therefore, quite handy.

The if statement compares maxp with *(p2 + j) or p2 [j] or array [j]. You will easily understand the logic of getting the maximum or greatest number in * (p2 + j). At the end of the iterations, * (p2 + j) which is stored at location p2 + j contains the maximum value in the array, and therefore we are returning an address or reference to the called function. In this example