```
for ( ptr = arr + 4 ; ptr >= arr ; ptr-- )
printf( "%d", arr[ ptr - arr ] ) ;
}
```

# Output

3 2 1 0

# Explanation

A picture is worth a thousand words. Going by this dictum, the following figure should add clarity to your understanding of the program.

![](bbox=[0.05, 0.42, 0.48, 0.58])

Figure 2.16

Now things are getting really complicated, as the printf( ) would justify. Let us begin with the for loop. Firstly ptr is assigned the address 6012, the address of the fourth integer from the base address. Since this address is greater than the base address, the condition is satisfied and the control reaches printf( ). What does arr [ ptr - arr ] evaluate to? ptr - arr means 6012 - 6004, which yields 4, and hence arr[4] prints out the fourth element of the array. Then ptr-- reduces ptr to 6010. Since 6010 is greater than the base address 6004, the condition is satisfied and once again the control reaches the printf( ). This time ptr - arr becomes 6010 - 6004, i.e. 3. Thus arr[3] prints out 3. This process is repeated till all the integers in the array have been printed out.

Possibly an easier way of understanding the expression ptr - arr would be as follows. Suppose ptr contains 6012 and arr contains 6004. We can then view the subtraction as ( arr + 4 - arr ), since ptr is nothing but arr + 4. Now I suppose its quite logical to expect the result of the subtraction as 4.

```
(21) main()
{
 static int a[] = { 0, 1, 2, 3, 4 };
 static int *p[] = { a, a + 1, a + 2, a + 3, a + 4 };
 int **ptr = p;
 printf( "\n%u %d ", *a, *a ) ;
 printf( "\n%u %u %d ", p, *p, **p ) ;
 printf( "\n%u %u %d", ptr, *ptr, **ptr ) ;
}
```

# Output

6004 0
9016 6004 0
9016 6004 0

# Explanation

Look at the initialisation of the array p[ ]. During initialisation, the addresses of various elements of the array a[ ] are stored in the array p[ ]. Since the array p[ ] contains addresses of integers, it has been declared as an array of pointers to integers. Figure 2.17 showed the contents of array a[ ] and p[ ]. In the variable ptr, the base address of the array p[ ], i.e. 9016 is stored. Since this address is the address of p[0], which itself is a pointer, ptr has been declared as pointer to an integer pointer.

Let us understand the first printf( ) now.