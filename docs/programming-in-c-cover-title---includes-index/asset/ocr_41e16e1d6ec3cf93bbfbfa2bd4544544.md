In the given piece of code, 20 (i.e an integer) is given as an input argument to the function malloc, while it actually expects an unsigned int. The compiler can implicitly type cast it to unsigned int, both types being compatible. Thus, the given code is free from errors. Thus, it will be wrong to say that int and size_t are compatible types because size_t is actually not a type.

# 28. What is memory leak?

> Backward Reference: Refer Section 7.6.1 for a description on memory leak.

# 29. What is the biggest advantage of using arrays and what is the biggest disadvantage of using statically allocated arrays?

The biggest advantage of using arrays is the direct addressing scheme supported by the arrays. Direct addressing means that any location an array can be directly accessed by using an index (subscript) value. The time required to access any value is the same irrespective of location of the value. The biggest disadvantage of using statically allocated arrays is that the static memory allocation most of the times leads to memory wastage.

Consider the following scenario that illustrates how static memory allocation leads to memory wastage. Suppose there are 200 students in a class of computing course. The instructor of the course wants to store the marks of all the students and has created a statically allocated array of type float. Since he or she actually does not know the number of students who are actually going to appear in the examination beforehand, he or she has to keep the size of the array as 200 (i.e. equal to the maximum number of students). This statically allocated array will take 800 bytes in the memory. However, suppose on the exam day, 25 students could not make it for the examination and remain absent. Thus, only 175 locations out of 200 allocated locations are actually used and 100 bytes of the memory space gets wasted.

# 30. How can I allocate a one-dimensional array dynamically?

A one-dimensional array can be allocated dynamically by using malloc or calloc memory allocation functions. Consider the following piece of code that makes use of the calloc/malloc function to dynamically create a one-dimensional array:

```
#include<stdio.h>
#include<alloc.h>
#include<stdlib.h> //<The prototype of the exit function is present in the header files stdlib.h and process.h
main()
{
int *array, size, i;
printf("Enter the size of array that you want to create\n");
scanf("%d",&size);
array=(int*)malloc(size*sizeof(int));
//array=(int*)calloc(size,sizeof(int)); //<Instead of the previous statement, this statement can also be used
if(array==NULL)
{
printf("Memory allocation function failed, memory space could not be allocated");
exit(0);
}
else
printf("Congrats!! array of size %d created successfully\n",size);
}
```