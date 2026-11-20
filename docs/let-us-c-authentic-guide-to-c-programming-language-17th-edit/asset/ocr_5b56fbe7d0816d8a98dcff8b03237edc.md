```
for ( m = 0 ; m <= 3 ; m++ )
printf ( "%d\n", * ( arr[m] ) );
return 0 ;
}
```

Figure 14.3 shows the contents and the arrangement of the array of pointers in memory. As you can observe, arr contains addresses of isolated int variables i, j, k and l. The for loop in the program picks up the addresses present in arr and prints the values present at these addresses.

![](bbox=[0.18, 0.35, 0.8, 0.55])

# Figure 14.3

An array of pointers can even contain the addresses of other arrays' elements. The following program would justify this:

```
# include <stdio.h>
int main()
{
static int a[ ] = { 0, 1, 2, 3, 4 } ;
int *p [ ] = { a, a + 1, a + 2, a + 3, a + 4 } ;
printf ( "%u %u %d\n", p, *p, * ( *p ) ) ;
return 0 ;
}
```

I would leave it for you to figure out the output of this program.