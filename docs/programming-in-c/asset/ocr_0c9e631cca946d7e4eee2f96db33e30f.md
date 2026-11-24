```
Result of the program
enter the numbers
3 2 1 8 55 4
nth smallest element is to be found-enter n
3
the 3 smallest element= 3
```

The method is known as sorting by straight exchange, because the exchange is a dominant characteristic of the sorting process as seen. The process involved comparing and exchanging items till all items were sorted. In the previous algorithm we found that in each iteration one element ascended to its appropriate level, depending upon the value, like a bubble. Hence it can be called bubble sort.

# SORTING BY INSERTION

We will now discuss the insertion sort which is a different method to sort an array of numbers.

The algorithm for the insertion Sort is given below:

```
int I , j , x, a [n] ;
for ( I = 1 ; I < = n - 1 ; I + + )
{
x = a [ I ] ;
j = I ;
while ( x < a [ j - 1 ]) && ( j > 0 )
{
a [ j ] = a [ j - 1 ] ;
j = j - 1 ;
}
a [ j ] = x
}
```

We will check whether the algorithm does the job by taking a test case and executing it manually.

Let the array for sorting be as given below:

40, 50, 10, 30, 9

Let us see what happens in each iteration corresponding to for.

Iteration 1 I = 1
x = a [ I ]
therefore x = 50
j = I = 1
Is x < a [ j - 1 ] i.e., a[0]
i.e., is 50 < 40
No. Therefore the while loop will not execute.
a[j] = x or a [ 1 ] = 50
no change, no insertion.

Iteration 2 I = 2