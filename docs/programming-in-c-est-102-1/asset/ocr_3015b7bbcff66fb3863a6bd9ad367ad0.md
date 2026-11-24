```
//Bubble sort algorithm
printf("Bubble sort algorithm began:----------\n");
for(i=0;i<n-1;i++)
{
    for (j=0;j<n-i-1;j++)
    {
        if (a[j] > a[j + 1])
        {
            temp = a[j];
            a[j] = a[j + 1];
            a[j + 1 ] = temp;
        }
    }
}
printf("Sorted Elements in array are:");
for(i=0;i<n;i++)
{
    printf("%d ",a[i]);
}
printf("\n\n");
return 0;
}
```

# OUTPUT

```
Enter size of array: 5
Enter 5 elements in the array :
8
5
7
1
2
Elements in array are:8 5 7 1 2
Bubble sort algorithm began: -------
Sorted Elements in array are: 1 2 5 7 8
```