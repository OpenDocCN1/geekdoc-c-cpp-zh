# 5.1.9.2 Pointer to an Array in C

Pointer to an array is also known as array pointer. We are using the pointer to access the components of the array.

```
int a[3] = {3, 4, 5 };
int *ptr = a;
```

In the above code we have a pointer ptr that focuses to the 0th component of the array that is 3. We can likewise declare a pointer that can point to whole array rather than just a single component of the array.

Syntax:
data type (*var name)[size of array];

# Declaration of the pointer to an array:

```
int b[5] = { 1, 2, 3, 4, 5 };
int ( * ptr)[5] = &b;
```

# Example 12: To demonstrate pointer to an array.

```
#include <stdio.h>
int main()
{
int b[5] = { 1, 2, 3, 4, 5 };
int(*a)[5];
int i = 0;
// Points to the whole array b
a = &b;
for (i = 0; i < 5; i++)
printf("%d\n", *(*a+i));
return 0;
}
```

# OUTPUT

```
1
2
3
4
5
```