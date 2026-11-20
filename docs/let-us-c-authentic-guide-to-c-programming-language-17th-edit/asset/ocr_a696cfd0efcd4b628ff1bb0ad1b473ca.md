And here is the output...

```
1034 56
1036 45
1444 34
1446 78
```

Here p is a pointer to an array of two integers. Note that the parentheses in the declaration of p are necessary. Absence of them would make p an array of 2 integer pointers. Array of pointers is covered in a later section for this chapter.

In the outer for loop, each time we store the address of a new 1-D array. Thus, first time through this loop, p would contain the address of the zeroth 1-D array. This address is then assigned to an integer pointer pint. Lastly, in the inner for loop using the pointer pint, we have printed the individual elements of the 1-D array to which p is pointing.

But why should we use a pointer to an array to print elements of a 2-D array. Is there any situation where we can appreciate its usage better? The entity pointer to an array is immensely useful when we need to pass a 2-D array to a function. This is discussed in the next section.

# Passing 2-D Array to a Function

The following program shows how we can pass a 2-D array to a function.

```
/* Passing 2-D array to a function */
#include <stdio.h>
void display ( int q[][4], int, int );
int main()
{
100 101 102 103
0 1 2 3
5 6 7 8
9 0 1 2
};
display ( a, 3, 4 );
return 0;
}
void display ( int q[][4], int row, int col )
{
```