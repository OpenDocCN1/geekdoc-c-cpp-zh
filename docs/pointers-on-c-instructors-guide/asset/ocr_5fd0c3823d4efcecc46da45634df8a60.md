```
}
fprintf( stderr, "Invalid request: %s\n", request_type );
/*
** Return TRUE so that the main transaction loop keeps going.
*/
return TRUE;
}
```

# Solution 15.11d

Defining all of the I/O functions in one module simplifies accessing the inventory file from other parts of the program as well as enhancing future maintainability. This module uses the part number to determine the position in the file where a part is stored; fseek is used to position the file to the proper location before reading or writing. Because there is no part number zero, that location in the file is used to store information about the inventory file itself, specifically, the largest part number currently in use and the part number of the earliest deleted part in the file. In principle, these values need not be written to the file until just before it is closed. This program writes them whenever they change so that no information will be lost if the program is interrupted or aborts.

Note that the file is opened in binary mode because we are writing binary data. On some systems, forgetting this will cause end-of-line processing to be done, damaging the file. For example, the quantity twelve is indistinguishable from a newline character; if this were in fact written as a carriage-return/newline pair, the resulting record would be longer than it ought to and would overwrite the beginning of the next part.

```
/*
** Declarations and prototypes for I/O functions.
*/
/*
** Open the inventory file. Takes the filename as the only argument and
** returns a boolean: TRUE if successful, else FALSE.
*/
int open_file( char const *filename );
/*
** Close the inventory file.
*/
void close_file( void );
/*
** Return the number of the last part on file.
*/
Part_number last_part_number( void );
/*
** Return the next available part number.
*/
Part_number next_part_number( void );
```