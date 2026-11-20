```
```c
if ( inhandle == -1 )
{
    puts ( "Cannot open file" ) ;
    exit ( 1 ) ;
}

printf ( "\\nEnter target file name" ) ;
gets ( target ) ;

outhandle = open ( target, O_CREAT | O_BINARY | O_WRONLY,
                   S_IWRITE ) ;
if ( outhandle == -1 )
{
    puts ( "Cannot open file" ) ;
    close ( inhandle ) ;
    exit ( 2 ) ;
}

while ( 1 )
{
    bytes = read ( inhandle, buffer, 512 ) ;

    if ( bytes > 0 )
        write ( outhandle, buffer, bytes ) ;
    else
        break ;
}

close ( inhandle ) ;
close ( outhandle ) ;
return 0 ;
}
```
```

# Declaring the Buffer

The first difference that you will notice in this program is that we declare a character buffer,

```
```c
char buffer[ 512 ] ;
```
```

This is the buffer in which the data read from the file will be placed. The size of this buffer is important for efficient operation. Depending on the