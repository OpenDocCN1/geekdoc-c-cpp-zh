(p2 + 3) is the address of the greatest number in the array. After return from the function, max gets the value of p2 + j. In the printf *max which is the value stored in max is printed. We have already defined max as a pointer to an integer in the main function. Thus, the function fung returns the address of a value or a pointer, and by returning the address, the value is retrieved automatically by the main function.

# ARRAYS AND POINTERS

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