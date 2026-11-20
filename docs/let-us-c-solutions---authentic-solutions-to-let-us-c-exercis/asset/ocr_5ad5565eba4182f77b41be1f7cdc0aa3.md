```
ch = ch + 128 ; /* encrypt */
putc ( ch, ft ) ;
}
}
void decode( )
{
int ch ;
while ( ( ch = getc ( fs ) ) != EOF )
{
ch = ch - 128 ; /* decrypt */
putc ( ch, ft ) ;
}
}
```

(2) Substitution cipher: In this cipher for each character read from the source file a corresponding predetermined character is written to the target file.

For example, if character 'A' is read from the source file, and if we have decided that every 'A' is to be substituted by '1', then a '1' would be written to the target file in place of every 'A'. Similarly, every 'B' would be substituted by '5' and so on.

Program:

```
/* Encrypt / Decrypt a file using substitution cipher */
/* Type the strings in arr1 and arr2 very meticulously */
/* Include <stdio.h> */
#include <stdio.h>
FILE *fs, *ft ;
void code( ) ;
void decode( ) ;
int main ( int argc, char *argv[ ] )
{
if ( argc != 4 )
{
puts ( "Improper usage. Correct usage is:\n" ) ;
puts ( "CH19Bd2 <source file> <target file> C/D\n" ) ;
exit ( 1 ) ;
}
fs = fopen ( argv[ 1 ], "r" ) ;
if ( fs == NULL )
```