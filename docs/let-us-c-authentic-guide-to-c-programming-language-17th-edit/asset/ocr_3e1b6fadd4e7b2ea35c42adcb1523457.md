```
int i, j;
for (i = 0; i < row; ++i)
{
for (j = 0; j < col; ++j)
printf("%d ", *(*(q+i)+j));
printf("\n");
}
printf("\n");
}
```

And here is the output...

1 2 3 4
5 6 7 8
9 0 1 6

In the display() function, we have collected the base address of the 2-D array being passed to it in q, where q is pointer to an array of 4 integers. The declaration of q looks like this:

```
int *q[4];
```

This is same as saying int ( * q)[ 4 ]. The only advantage in using the form q[ ][ 4 ] is that, we can now use the more familiar expression q[ i ][ j ] to access array elements.

# Array of Pointers

The way there can be an array of ints or an array of floats, similarly, there can be an array of pointers. An array of pointers would be a collection of addresses. The addresses present in it can be addresses of isolated variables or addresses of array elements or any other addresses. All rules that apply to an ordinary array apply to the array of pointers as well. I think a program would clarify the concept.

```
#include stdio.h
int main( )
{
int *arr[4]; /* array of integer pointers */
int i = 31, j = 5, k = 19, l = 71, m;
arr[ 0 ] = &i;
arr[ 1 ] = &j;
arr[ 2 ] = &k
```