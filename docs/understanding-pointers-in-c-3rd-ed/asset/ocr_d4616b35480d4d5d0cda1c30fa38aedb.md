```
{
    puts ( "Unable to Open" ) ;
    exit( ) ;
}
```

```
fseek ( ft, 11L, SEEK_SET ) ;

fseek ( fp, 0L, SEEK_CUR ) ;
fread ( &h, sizeof ( h ), 1, fp ) ;
```

```
for ( i = 0 ; i < h.fhsize / 14 ; i++ )
{
    fread ( &fd, sizeof ( fd ), 1, fp ) ;

    strcpy ( f[i].name, fd.name ) ;
    f[i].type = fd.type ;
    f[i].bytes = fd.length ;

    if ( fd.type == 'f' )
        f[i].dec = fd.dec ;
}
```

```
clrscr( ) ;
for ( i = 0 ; i < h.fhsize / 14 ; i++ )
{
    gotorc ( 3, 6 + 10 * i ) ;
    printf ( "%s", f[i].name ) ;
}
```

```
j = 0 ;
k = 4 ;
fseek ( fp, 8L + h.fhsize, SEEK_SET ) ;

while ( fread ( &ind, sizeof ( ind ), 1, ft ) == 1 )
{
    fseek ( fp, ( ind - 1 ) * h.byte_rec, SEEK_CUR ) ;
```

```
for ( i = 0 ; i < h.fhsize / 14 ; i++ )
{
    gotorc ( k, 6 + 10 * i ) ;
    if ( f[i].type == 'i' )
    {
        if ( fread ( &num, sizeof ( num ), 1, fp ) )
            printf ( "%d", num ) ;
    }
    else if ( f[i].type == 'f' )
    {
        if ( fread ( &decif, sizeof ( decif ), 1, fp ) )
            printf ( "%.*f", f[i].dec, decif ) ;
    }
    else if ( f[i].type == 's' )
    {
        if ( fread ( &str, f[i].bytes, 1, fp ) == 1 )
            printf ( "%s", str ) ;
    }
}
```

```
fseek ( fp, 8L + h.fhsize, SEEK_SET ) ;
k++ ;
j++ ;

}
getch( ) ;
fclose ( fp ) ;
fclose ( ft ) ;

}
```

```
gotorc ( int x, int y )
{
    union REGS i, o ;

    i.h.ah = 2 ;
    i.h.dl = y ;
    i.h.dh = x ;
    i.h.bh = 0 ;

    int86 ( 0x10, &i, &i ) ;
}
```