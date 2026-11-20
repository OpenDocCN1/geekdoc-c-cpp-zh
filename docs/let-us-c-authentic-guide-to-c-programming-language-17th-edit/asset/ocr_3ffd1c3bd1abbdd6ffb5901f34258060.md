```
if ( argc != 3 )
    {
        printf ( "Command line argument error!\n" );
        exit ( 1 );
    }
```

Rest of the program is same as the earlier file-copy program.

One final comment... the while loop that we have used in our program can be written in a more compact form, as shown below.

```
while ( ( ch = fgetc ( fs ) ) != EOF )
    {
        fputc ( ch, ft );
    }
```

This avoids the usage of an indefinite loop and a break statement to come out of this loop. Here, first fgetc ( fs ) gets the character from the file, assigns it to the variable ch, and then ch is compared against EOF. Remember that it is necessary to put the expression

```
ch = fgetc ( fs )
```

within a pair of parentheses, so that first the character read is assigned to variable ch and then it is compared with EOF.

There is one more way of writing the while loop. It is shown below.

```
while ( !feof ( fs ) )
    {
        ch = fgetc ( fs );
        fputc ( ch, ft );
    }
```

Here, feof ( ) is a macro that returns a 0 if end of file is not reached. Hence we use the ! operator to negate this 0 to the truth value. When the end of file is reached, feof ( ) returns a non-zero value, ! makes it 0 and since now the condition evaluates to false, the while loop gets terminated.

Note that the following three methods for opening a file are same, since in each one of them, essentially a base address of the string (pointer to a string) is being passed to fopen ( ).

```
fp = fopen ( "PR1.C", "r" );
```