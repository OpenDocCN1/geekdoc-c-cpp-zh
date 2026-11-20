```
}
return 1 ;
}
```

+   (5) What is the difference between function declaration and function definition? Which of the two—function redefinition or function redeclaration is an error, and why?

Function declaration specifies the function name, return type and parameters without the function body.

Function definition refers to the actual function that specifies the function name, return type and parameters with the function body.

Function redefinition is an error, whereas function redeclaration is not an error. This is because redeclaration is a promise that down the line the compiler would encounter a function with the given name, parameters and return type. This promise can be made any number of times. Unlike this, if the same function is defined multiple times, then during the call it will not know to which definition should control be transferred to.

+   (6) Write a code snippet to carry out the following operations:

+   Open a file ‘records.dat’ in read binary mode.
+   Skip first 200 bytes from the beginning of the file.
+   Read next 20 bytes into an array arr[ ].

```
#include <stdio.h>
#include <stdlib.h>
int main( )
{
    FILE *fp ;
    char arr[ 25 ] ;
    fp = fopen ( "records.dat", "rb" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file\n" ) ;
        exit ( 1 ) ;
    }
    fseek ( fp, 200L, SEEK_SET ) ;
    fread ( arr, 20, 1, fp ) ;
```