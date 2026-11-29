The following figure would lead to a better understanding of the program.

![](bbox=[0.05, 0.16, 0.47, 0.45])

In the initialisation part, ptr is assigned the address of the last element in the array. This is because arr+4 gives the address of the fourth integer from the base address. First time through the loop the condition evaluates to true, since the address of the fourth element (6012) would certainly be bigger than the base address (6004) of the array. Next, the control reaches printf( ), which prints out the value at address contained in ptr, i.e value at address 6012. Next, the statement ptr-- gets executed which reduces ptr to 6010. Since 6010 is also bigger than 6004, the condition is satisfied once again, and the value at 6010 gets printed through the printf( ). This process is repeated for all the array elements.

```
(19) main()
{
   int arr[] = { 0, 1, 2, 3, 4 };
   int i, *ptr ;
   for ( ptr = arr + 4, i = 0 ; i <= 4 ; i++ )
      printf( "%d", ptr[i] ;
}
```

# Output

```
4 3 2 1 0
```

# Explanation

![](bbox=[0.55, 0.23, 0.95, 0.41])

The above figure shows the arrangement of the array elements in memory.

In the initialisation part of the for loop, ptr is assigned a value 6012, since arr+4 gives the address of the fourth integer from the base address of the array. Here, the variable i is also initialised to 0. Since the condition is satisfied for the first time (i being 0), the printf( ) prints out the value of ptr[i]- But what is ptr[i]-? Nothing but *( ptr - i ). And since i is 0, *( ptr - i ) evaluates to *( 6012 - 0 ), i.e. 4. Then the control reaches i++ where i is incremented to 1. Next, the condition is checked and since it evaluates to true, the printf( ) prints out the value of ptr[i]- Since this time i is 1, ptr[i] becomes *( ptr - 1 ), i.e. *( 6012 - 1 ), i.e. *( 6010 ). Thus the value 3 gets printed. Likewise, 2, 1 and 0 also get printed subsequent times through the for loop.

```
(20) main()
{
   int arr[] = { 0, 1, 2, 3, 4 };
   int *ptr ;
```