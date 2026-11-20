```
break;
}
}
}
printf("\nSorted Numbers are:\n");
for (i = 0; i <= 24; i++)
printf ("%d\n", a[i]);
return 0;
}
```

# (e) Write a program which performs the following tasks:

+   * initialize an integer array of 10 elements in main()
+   * pass the entire array to a function modify()
+   * in modify() multiply each element of array by 3
+   * return the control to main() and print the new array elements in main()

# Program:

```
/* Program to pass the entire array & multiply each element by 3 */
#include <stdio.h>
void modify (int *arr, int n);
int main()
{
int i;
static int array[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
printf ("\nOriginal Array is:\n");
for (i = 0; i < 10; i++)
printf ("%d", array[i]);
modify (array, 10);
```