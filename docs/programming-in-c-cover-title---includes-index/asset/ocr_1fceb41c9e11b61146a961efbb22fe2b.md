24. Given the declaration statement, int array[10];i=2; what are the types of expressions array, Garry, *array, array[i]?

+   The types of expressions:
+   array is int* (i.e. pointer to the first element of array)
+   Garry is int*()[10] (i.e. pointer to the entire array)
+   *array is int (i.e. value of first element of the array)
+   array[i] is int (i.e. value of (i+1)th element of the array)

25. Given the declaration statement, int array[10][10];i=j=2; what are the types of expressions array, Garry, *array, array[i], **array, array[i][j]?

+   The types of expressions:
+   array is int*()[10] (i.e. pointer to the first row of array)
+   Garry is int*()[10][10] (i.e. pointer to the entire array)
+   *array is int*()[10] (i.e. pointer to first element in the first row of array)
+   array[i] is int* (i.e. pointer to first element in (i+1)th row of the array )
+   **array is int (i.e. value of first element in first row of the array)
+   array[i][j] is int (i.e. value of element in (i+1)th row and (j+1)th column of the array)

# Code Snippets

Determine the output of the following code snippets. Assume that the inclusion of the required header files has been made and there is no prototyping error due to them.

```
26. main()
{
 char *pl,q2;
 printf("%d %d ",sizeof(pl),sizeof(q2));
}
```

```
27. main()
{
 printf("%d %d %d ",sizeof(char),sizeof(int),sizeof(float));
}
```

```
28. main()
{
 char far *pl, near *p2, huge *p3;
 printf("%d %d %d ",sizeof(p1),sizeof(p2),sizeof(p3));
}
```

```
29. main()
{
 int a=10;
 int *ptr=&a;
 printf("%d %d",*++ptr,*ptr++);
}
```

```
30. main()
{
 int a=10;
 int *ptr=&a;
 printf("%d %d",*ptr++,++*ptr);
}
```