```
k = num >> 1 ;
printf( "\n%% right shift 1 gives ", num ) ; showbits( k ) ;
k = num >> 2 ;
printf( "\n%% right shift 2 gives ", num ) ; showbits( k ) ;
k = num << 1 ;
printf( "\n%% left shift 1 gives ", num ) ; showbits( k ) ;
k = num << 2 ;
printf( "\n%% left shift 2 gives ", num ) ; showbits( k ) ;
return 0 ;
}
void showbits( unsigned char n )
{
int i ;
unsigned char j, k, andmask ;
for ( i = 7 ; i >= 0 ; i-- )
{
j = i ;
andmask = 1 << j ;
k = n & andmask ;
k == 0 ? printf( "0" ) : printf( "1" ) ;
}
}
```

The output of the above program would be...

```
Decimal 225 is same as binary 11100001
225 right shift 1 gives 01110000
225 right shift 2 gives 00111000
225 left shift 1 gives 11000010
225 left shift 2 gives 10000100
```

Note that shifting the operand 1 bit to right is same as dividing it by 2 and ignoring the remainder. Thus,

```
64 >> 1 gives 32
64 >> 2 gives 16
128 >> 2 gives 32
```

but,

```
27 >> 1 is 13
49 >> 1 is 24
```