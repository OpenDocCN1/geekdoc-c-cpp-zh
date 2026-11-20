```
Columns 0123456789012345678901234567890
weight is 63 kg
weight is 63 kg
weight is 63 kg
weight is 63 kg
weight is 63 kg
weight is 63 kg
weight is 63 kg
```

Specifying the field width can be useful in creating tables of numeric values with the widths lined up properly, as the following program demonstrates:

```
# include <stdio.h>
int main()
{
printf ( "%10.1f %10.1f %10.1f\n", 5.0, 13.5, 133.9 ) ;
printf ( "%10.1f %10.1f %10.1f\n", 305.0, 1200.9, 3005.3 ) ;
return 0 ;
}
```

This results into a much better output...

```
012345678901234567890123456789012345678901
5.0 13.5 133.9
305.0 1200.9 3005.3
```

Note that the specifier %10.1f specifies that a float be printed right-aligned within 10 columns, with one place beyond the decimal point.

The format specifiers can be used even while displaying a string of characters. The following program would clarify this point:

```
# include <stdio.h>
int main ( )
{
char firstname1 [ ] = "Sandy" ;
char surname1 [ ] = "Malya" ;
char firstname2 [ ] = "AjayKumar" ;
char surname2 [ ] = "Gurubaxani" ;
printf ( "%20s%20s\n", firstname1, surname1 ) ;
printf ( "%20s%20s\n", firstname2, surname2 ) ;
return 0 ;
}
```