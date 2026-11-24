# Experiment 21: Compute sum of the elements stored in an array using pointers and user defined function.

```
//Compute sum of the elements stored in an array using pointers and user defined function.
#include <stdio.h>
void sumofarray(int *ptr,int n);
int main()
{
int arr[10];
int n, i;
int *ptr = arr;
printf("Enter size of an array: ");
scanf("%d",&n);
printf("Enter the elements in the array:\n");
for (i = 0; i < n; i++)
{
scanf("%d", (ptr + i));
}
sumofarray(ptr,n);
return 0;
}
//Function to sum the elements of an array
void sumofarray(int *ptr,int n)
{
int i, sum=0;
for (i = 0; i < n; i++)
{
sum = sum + *(ptr + i);
}
printf("The sum of the array elements is %d \\n",sum);
}
```

# OUTPUT

```
Enter size of an array: 5
Enter the elements in the array:
```