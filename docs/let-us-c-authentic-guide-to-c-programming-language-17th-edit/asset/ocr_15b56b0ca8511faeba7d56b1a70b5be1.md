# Program

```
/* Check whether a year is leap or not */
# include <stdio.h>
int main()
{
    int year ;
    printf ( "\nEnter year: " ) ;
    scanf ( "%d", &year ) ;
    if ( year % 400 == 0 || year % 100 != 0 && year % 4 == 0 )
        printf ( "Leap year\n" ) ;
    else
        printf ( "Not a leap year\n" ) ;
    return 0 ;
}
```

# Output

Enter year: 1900
Not a leap year

# Problem 4.2

If a character is entered through the keyboard, write a program to determine whether the character is a capital letter, a small case letter, a digit or a special symbol.

The following table shows the range of ASCII values for various characters:

| Characters | ASCII Values |
| :--- | :--- |
| A - Z | 65 - 90 |
| a - z | 97 - 122 |
| 0 - 9 | 48 - 57 |
| special symbols | 0 - 47, 58 - 64, 91 - 96, 123 - 127 |

# Program

```
/* Check type of character entered from the keyboard */
```