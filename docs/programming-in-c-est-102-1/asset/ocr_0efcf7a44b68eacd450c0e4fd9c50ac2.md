```
```c
int a[20],i,n,flag,x;
printf("Enter size of array: ");
scanf("%d",&n);
//Entering the elements into an array
printf("Enter %d elements in the array \\n", n);
for(i=0;i<n;i++)
{
scanf("%d",&a[i]);
}
// printing the elements of an array
printf("\\nElements in array are:");
for(i=0;i<n;i++)
{
printf("%d ",a[i]);
}
//Entering the element to search
printf("\\nEnter the number to search:=");
scanf("%d",&x);
for(i=0;i<n;i++)
{
if (a[i]==x)
{
flag=1;
break;
return i;
}
}
if (flag )
{
printf("\\nThe number is present in the array at index %d \\n",i);
}
else {
printf("\\nThe number is not present in the array\\n");
}
```
```