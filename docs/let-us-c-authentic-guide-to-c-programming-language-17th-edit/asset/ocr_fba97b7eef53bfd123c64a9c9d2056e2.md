```
#include <stdio.h>
# include <stdlib.h>
int main( )
{
    FILE *fp ;
    char ch, source[ 67 ] ;
    int count = 1 ;
    printf( "\nEnter file name. " ) ;
    scanf( "%s", source ) ;
    fp = fopen( source, "r" ) ;
    if ( fp == NULL )
    {
        puts( "Unable to open the file." ) ; exit( 0 ) ;
    }
    printf( "\n%3d: ", count ) ;
    while ( ( ch = fgetc( fp ) ) != EOF )
    {
        count++ ;
        printf( "\n%3d: ", count ) ;
    }
    else
        printf( "%c", ch ) ;
    }
    fclose ( fp ) ;
    return 0 ;
}
```

# Output

Enter the file name: Sample.txt
1: What is this life
2: if full of care
3: We have not time
4: to stand and stare!

# Problem 19.2

Write a program to append the contents of one file at the end of another.