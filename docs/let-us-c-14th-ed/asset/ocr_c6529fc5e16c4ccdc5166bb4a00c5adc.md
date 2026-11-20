```
j = num & 0x08 ;
if ( j == 0 )
    printf ( "\nIts third bit is off" ) ;
else
{
    printf ( "\nIts third bit is on" ) ;
    num = num & 0xF7 ;
    printf ( "\nNew value of num = %d", showbits ( num ) ) ;
    showbits ( num ) ;
    j = num & 0x08 ;
    if ( j == 0 )
        printf ( "\nNow its third bit is turned off" ) ;
}
return 0 ;
}
```

```
void showbits ( unsigned char n )
{
    int i ;
    unsigned char j, k, andmask ;
    for ( i = 7 ; i >= 0 ; i-- )
    {
        j = i ;
        andmask = 1 << j ;
        k = n & andmask ;
        k == 0 ? printf ( "0" ) : printf ( "1" ) ;
    }
}
```

And here is the output...

Value of num = 10101101
Its fifth bit is on
Its third bit is on
New value of num = 10100101
Now its third bit is turned off

Note the use of && operator in the statements: