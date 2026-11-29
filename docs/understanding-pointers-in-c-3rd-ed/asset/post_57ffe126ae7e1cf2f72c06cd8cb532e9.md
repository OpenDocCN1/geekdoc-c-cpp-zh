
```c
( type == 'i' )
    p = ( union fieldlist * ) p -> x.link ;
if ( type == 'f' )
    p = ( union fieldlist * ) p -> n.link ;
if ( type == 's' )
    p = ( union fieldlist * ) p -> s.link ;
}
if ( type == 'i' )
    q = ( union fieldlist * ) p -> x.link ;
if ( type == 'f' )
    q = ( union fieldlist * ) p -> n.link ;
if ( type == 's' )
    q = ( union fieldlist * ) p -> s ;
;
if ( q == NULL || q == s )
{
    s = p ;
    break ;
}
}
}
p = *start ;
if ( type == 's' )
{
    while ( p != NULL )
    {
        fwrite ( &p -> s.ind, sizeof ( p -> s.ind ), 1, ft ) ;
        p = ( union fieldlist * ) p -> s.link ;
    }
}
else if ( type == 'f' )
{
    while ( p != NULL )
    {
        fwrite ( &p -> n.ind, sizeof ( p -> n.ind ), 1, ft ) ;
        p = ( union fieldlist * ) p -> n.link ;
    }
}
else
{
    while ( p != NULL )
    {
        fwrite ( &p -> x.ind, sizeof ( p -> x.ind ), 1, ft ) ;
        p = ( union fieldlist * ) p -> x.link ;
    }
}
}
list_irec()
{
    FILE *fp, *ft ;
    int i = 0, j = 8, k = 0, len ;
    int num, ind ;
    float decif ;
    char str[20], ch, filename[13] ;

    clrscr() ;
    printf ( "Enter the DataBase File to Read : " ) ;
    fflush ( stdin ) ;
    gets ( filename ) ;

    fp = fopen ( filename, "rb" ) ;
    if ( fp == NULL )
    {
        puts ( "Unable to Open" ) ;
        exit() ;
    }

    printf ( "\nEnter the Index File to Use: " ) ;
    fflush ( stdin ) ;
    gets ( filename ) ;
    ft = fopen ( filename, "rb" ) ;
    if ( ft == NULL )
```

```c
{
    puts ( "Unable to Open" ) ;
    exit( ) ;
}
```

```c
fseek ( ft, 11L, SEEK_SET ) ;

fseek ( fp, 0L, SEEK_CUR ) ;
fread ( &h, sizeof ( h ), 1, fp ) ;
```

```c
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

```c
clrscr( ) ;
for ( i = 0 ; i < h.fhsize / 14 ; i++ )
{
    gotorc ( 3, 6 + 10 * i ) ;
    printf ( "%s", f[i].name ) ;
}
```

```c
j = 0 ;
k = 4 ;
fseek ( fp, 8L + h.fhsize, SEEK_SET ) ;

while ( fread ( &ind, sizeof ( ind ), 1, ft ) == 1 )
{
    fseek ( fp, ( ind - 1 ) * h.byte_rec, SEEK_CUR ) ;
```

```c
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

```c
fseek ( fp, 8L + h.fhsize, SEEK_SET ) ;
k++ ;
j++ ;

}
getch( ) ;
fclose ( fp ) ;
fclose ( ft ) ;

}
```

```c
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

}

On executing the program a menu containing the following items pops up:

- 1. Create Database File and Add Records
- 2. Index Database File
- 3. List Indexed Records
- 0. Exit

On selecting the first item we are asked to build the structure of the records to be stored in the file. While building this structure we can create fields of types string, integer, or float. For the sake of programming convenience we have restricted the number of fields that can be added to the structure to 10. Each time you add a field you are prompted to enter its name, type, size and precision. If field type is integer or float the size of the field is assumed to be 2 and 4 bytes respectively. Precision indicates number of places after the decimal point and hence is relevant only for a field of the type float. To indicate the type of the field you must type 's' for string, 'i' for integer and 'f' for float. To indicate that you are through with entry of fields you should simply hit enter in the field Name. Once the structure has been created you are asked to enter records.

After this we can create an index file for the database by selecting the second menu option. While indexing the records we have the choice of creating an index based on any one field. Once the index file has been created we can list the records indexed according to the index file.

To help maintain a generic structure we have stored in the database file the information about the fields and a header containing the total number of records and the record size. The index file contains the name of the field on which the database has been indexed. This is followed by the positions of records in the database file had they been sorted according to the index field.

As the user enters the records they are written to the database file on a record-by-record basis. While creating the index file the records are read and a linked list is created. This linked list doesn't contain the entire record read from the database file. Instead, every node contains only the field value on which database is being indexed and position of the record in the database. While creating the index file the linked list is sorted and then the indexes are stored in an index file along with the field name on which the database has been indexed.

While listing the records firstly the database file and the index files are opened. Then one by one the positions of the records are picked up from the index file and the appropriate records are read from the database file. Every record read from the database file is then displayed on the screen.

## The Keyboard Queue

Every key we type first goes to a place called keyboard buffer before it gets processed. This buffer is 32 bytes big and occupies addresses 41Eh to 43Dh. As keys get collected in this buffer, they get processed on a first come first serve basis. This means that the keyboard buffer is nothing but a queue. The head and tail of this queue are stored at locations 41Ch and 41Ah respectively (refer Figure 7.4). The head and tail are really pointers, and therefore occupy 2 bytes each. Each of these pointers contains addresses that are offsets into the 32-byte buffer. When there is no key in the keyboard buffer both these pointers contain the offset address 1Eh. Note that this offset is from address 400h. This indicates that the queue is empty. Suppose we key in a Z. The ASCII code and the scan code of this key will get stored in bytes 41Eh and 41Fh respectively.

Here is the program...

```c
/* Program 85 */
#include <stdio.h>

unsigned char far *kb = ( unsigned char far * ) 0x41e ;
unsigned int far *tail = ( unsigned char far * ) 0x41a ;
unsigned int far *head = ( unsigned char far * ) 0x41c ;

void disp_key_buffer( void ) ;

void main()
{
    unsigned char ch = 0 ;

    fflush( stdin ) ;
    clrscr( ) ;
    printf( "hit q to exit" ) ;
    while ( ch != 'q' )
    {
        disp_key_buffer( ) ;
        ch = getch( ) ;
    }
}

void disp_key_buffer( void )
{
    int i ;

    clrscr( ) ;
    printf( "head = %x tail = %x\n\n", *head + 0x400, *tail + 0x400 ) ;

    printf( "Address Contents\n" ) ;
    for ( i = 0 ; i < 32 ; i += 2 )
        printf( "%7x %d %c %d\n", 0x41e + i, *( kb + i ), *( kb + i ),
                *( kb + i + 1 ) ) ;

    printf( "\n\nPress 'q' to exit or any key to continue" ) ;
}
```

![](img/6577173eed0a4e69b21775a979fdd704_233_0.png)

Figure 7.4

Since an element has been inserted in the queue, the tail pointer's value should be incremented to reflect this. Hence the value in 41Ah and 41Bh will now be 20h (1EH + 2), i.e. the offset of the next byte in the buffer. As we key in more characters, they would get stored beyond Z in the buffer. Each time a character is stored in the buffer the tail pointer would be suitably incremented. In the meanwhile, as we type characters, they would even get processed. Out of all the characters present in the buffer (queue), the one present at the head of the queue gets processed first. As each character gets processed, the head pointer (41Ch, 41Dh) is incremented to reflect this. As each character in the queue gets processed, the head moves towards the tail. If the buffer becomes full, the tail will wrap around to the beginning of the buffer (41Eh, 41Fh). Since the characters were also being processed, the character in the beginning of the buffer may have already been displayed on the screen. So these bytes can be re-utilized. You can notice that this is a circular queue at work. In conclusion we can say that the tail always points to the next free slot in the buffer, whereas, the head always points to the character to be processed/displayed. With this much knowledge we can now write a program to print the contents of the queue and the values of head and tail pointer, as each key is hit.
