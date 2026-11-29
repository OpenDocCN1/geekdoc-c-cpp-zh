# Output

10 20 30 40 50

# Explanation

First look at Figure 2.9. The array elements are stored in contiguous memory locations and each element is an integer, hence is occupying 2 locations.

![](bbox=[0.04, 0.38, 0.47, 0.52])

Figure 2.9

The expression &b[4] gives the address of b[4] (4010 in this case). From this address if we subtract 4, we get 4002. Or did you expect to get 4006? Remember that by subtracting 4 from 4010 what we mean is get the address of an integer, which is 4 integers to the left of the integer whose address is 4010. Now, address of the integer, which is 4 integers to the left of the integer whose address is 4010, is the address 4002. This address, 4002, is stored in k, which has been declared as a variable capable of holding an integer's address. First time through the for loop *k would result into 10, i.e. value at the address contained in k. k--> then increments k such that it contains the address of the next integer, i.e. 4004. Next time through the for loop *k would yield the value at address contained in k, i.e. value at the address 4004, which is 20. Similarly, the loop prints out the rest of the elements of the array.

```
(5) main()
{
    char a[] = "Visual C++" ;
    char *b = "Visual C++" ;
    printf ( "\n%u %d", sizeof ( a ), sizeof ( b ) ) ;
    printf ( "\n%u %d", sizeof ( "a" ), sizeof ( "b" ) ) ;
}
```

# Output

11 2
1 1

# Explanation

sizeof reports the number of bytes occupied by an entity in memory. The array a is reported to be of 11 bytes because there is a '\0' sitting at the end. b is a pointer hence its size is 2 bytes. *a and *b both yield a character 'V', whose size is one byte.

```
(6) main()
{
    /* Assume array begins at address 1200 */
    int arr[] = { 2, 3, 4, 1, 6 } ;
    printf ( "%u %d", arr, sizeof ( arr ) ) ;
}
```

# Output

1200 10

# Explanation