attempts to print the structure elements using the arrow operator with v, wherein lies the first error. On the left of the arrow operator, there must always be a pointer to a structure. On the other hand, function g( ) collects a pointer to a structure, which it uses in conjunction with the dot operator. The dot operator must always be preceded by a structure variable, never a pointer. Hence the second error message.

```
(2) main()
{
   struct
   {
      int num ;
      float f ;
      char mess[50] ;
   } m ;

   m.num = 1 ;
   m.f = 3.14 ;
   strcpy ( m.mess, "Everything looks rosy" ) ;

   printf ( "\n%u %u %u", &m.num, &m.f, m.mess ) ;
   printf ( "\n%d %f %s", m.num, m.f, m.mess ) ;
}
```

# Output

1401 1403 1407
1 3.140000 Everything looks rosy

# Explanation

In the elements num and f of the structure, 1 and 3.14 are stored. For assigning contents to the third element of the structure, i.e. the array mess[ ], strcpy( ), the string copy

function is used. Why use a string function for this? Could we not have said:

```
m.mess = "Everything looks rosy" ;
```

like when we assigned values to num and f? The answer is an emphatic NO! Unlike m.num and m.f, m.mess signifies an address, and a base address at that. Hence, it can't ever occur on the left-hand side of the assignment operator. In other words, m.mess is not a lvalue.

The first printf( ) prints the addresses of the three elements within the struct. The output goes to show that the elements of a struct are stored in contiguous memory locations. Address of m.num is found to be 1401. Since an int occupies two bytes in memory, address of the float, m.f, is 1403. Finally, the address of the array mess[ ] is 1407. This is four bytes ahead of the address of m.f, as a float is a four-byte entity.

The second printf( ) prints out the three elements of the structure.

```
(3) main()
{
   struct a
   {
      char arr[10] ;
      int i ;
      float b ;
   } v[2] ;

   /* assume that the first structure begins at address 1004 */
   printf ( "\n%u %u %u", v[0].arr, &v[0].i, &v[0].b ) ;
   printf ( "\n%u %u %u", v[1].arr, &v[1].i, &v[1].b ) ;
}
```