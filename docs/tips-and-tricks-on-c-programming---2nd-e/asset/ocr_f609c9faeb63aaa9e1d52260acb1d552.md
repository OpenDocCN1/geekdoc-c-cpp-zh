```
printf("\nIt is Not power of 2");
}
```

# Explanation

The logic says that if a number is a power of 2 then in the binary representation only one bit of the number is 1 and rest are 0. For example, 32 has a binary representation of 00100000. Now the expression n&n-1 will reset only one set of bit (1) from the number to 0. After this operation if the number is the power of 2, the set bit(1) will reset to 0. The resulting value will be 0 and the expression n & 0 gives 0. Hence, the condition evaluates as true. In this example, the if condition looks like (32 && (32 & 31)). This will evaluate as 0 and the condition will be true. For odd numbers the bitwise & operation will not result in 0 and hence the condition will be false.

# P. 19. Write a C program to find the smallest of three integers without using any comparison operators.

# Solution

```
main()
{
int a,b,c;
printf("Enter three Number:");
scanf("%d%d%d",&a,&b,&c);
if((a-b) & 32768)
{
if((a-c) & 32768)
printf("The Smallest Number is %d",a);
else
printf("The Smallest Number is %d",c);
```