one. The logic later in the function handles this case properly, but there is still the possibility that a runaway strlen will crash the program. For this reason, this solution uses the my_strlen function from question one.

Notice also that the value returned by my_strlen is being cast to an integer; this prevents the result of the subtraction from being promoted to unsigned.

```
/*
** Safe string concatenation.
**
*/

#include <string.h>
#include "string_len.h"

char *
my_strcat( char *dst, char const *src, int size )
{
    int     length;

    size -= 1;
    length = size - (int)my_strlen( dst, size );
    if ( length > 0 ) {
        strncat( dst, src, length );
        dst[ size ] = '\0';
    }

    return dst;
}
```

# Solution 9.4

+   5. This function calls strncat to do the work after adjusting the length parameter.

```
/*
** Append a string to the end of an existing one, ensuring that the destination
** buffer does not overflow.
**
*/

void
my_strncat( char *dest, char *src, int dest_len )
{
    register int  len;

/*
** Get length of existing string in destination buffer; deduct this
** length from dest_len.  The "+1" accounts for the terminating NUL byte
** that is appended.
*/
    len = strlen( dest );
    dest_len -= len + 1;

/*
```