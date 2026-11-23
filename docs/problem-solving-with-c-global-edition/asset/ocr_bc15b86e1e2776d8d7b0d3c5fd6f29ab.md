4. If strlen were not already defined for you, you could use the following definition:

```
int strlen(const char str[])
//Precondition: str contains a string value terminated
//with '\0'.
//Returns the number of characters in the string str (not
//counting '\0').
{
    int index = 0;
    while (str[index] != '\0')
        index++;
    return index;
}
```

5. The maximum number of characters is five because the sixth position is needed for the null terminator ('\0').

+   6. a. 1
+   b. 1
+   c. 5 (including the '\0')
+   d. 2 (including the '\0')
+   e. 6 (including the '\0')

7. These are not equivalent. The first of these places the null character '\0' in the array after the characters 'a', 'b', and 'c'. The second only assigns the successive positions 'a', 'b', and 'c' but does not put a '\0' anywhere.

```
int index = 0;
while ( our_string[index] != '\0' )
{
    our_string[index] = 'X';
    index++;
}
```

+   9. a. If the C-string variable does not have a null terminator, '\0', the loop can run beyond memory allocated for the C string, destroying the contents of memory there. To protect memory beyond the end of the array, change the while condition as shown in (b).
+   b. while (our_string[index] != '\0' && index < SIZE )

```
#include <cstring>
//needed to get the declaration of strcpy
...
strcpy(a_string, "Hello");
```

11. I did it my way!

12. The string "good, I hope." is too long for a_string. A chunk of memory that doesn't belong to the array a_string will be overwritten.