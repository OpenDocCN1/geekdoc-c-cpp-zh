```
```c
}
/*
 * sum the numbers in the array
 */
for( sum = inum = 0; inum < how_many; ++inum )
{
    /*
     * add number to sum
     */
    sum += nums[inum];
    /*
     * show running total
     */
    printf("\n%3d: %10ld %10ld",
        inum+1,nums[inum],sum);
}
/*
 * print the final total
 */
printf("\nThe sum of the %d numbers",how_many);
printf(" entered is %ld\n",sum);
/*
 * free the memory back to the heap
 */
free( (char *)nums );
return 0;
```
```