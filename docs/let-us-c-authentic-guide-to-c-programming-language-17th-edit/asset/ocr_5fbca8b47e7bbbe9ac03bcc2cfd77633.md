The output would be...

```
string = Bamboozled length = 10
string = Humpty Dumpty length = 15
```

The function xstrlen( ) is fairly simple. All that it does is, it keeps counting the characters till it reaches the end of the string, i.e. up to '\0'.

# strcpy( )

This function copies the contents of one string into another. The base addresses of the target and source strings should be supplied to this function. Here is an example of strcpy( ) in action...

```
#include <stdio.h>
...
int main( )
{
    char source[ ] = "Sayonara", target[ 20 ] ;
    strcpy( target, source ) ;
    printf( "source string = %s\n", source ) ;
    printf( "target string = %s\n", target ) ;
    return 0 ;
}
```

And here is the output...

```
source string = Sayonara
target string = Sayonara
```

On supplying the base addresses, strcpy( ) goes on copying the characters in source string into the target string till it encounters the end of source string ('\0'). It is our responsibility to see to it that the target string's dimension is big enough to hold the string being copied into it. Thus, a string gets copied into another, piece-meal, character-by-character. There is no short-cut for this. Let us now attempt to mimic strcpy( ), via our own string copy function, which we will call xstrcpy( ).

```
# include <stdio.h>
void xstrcpy( char *, char * ) ;
int main( )
{
    char source[ ] = "Sayonara", target[ 20 ] ;
    xstrcpy( target, source ) ;
```