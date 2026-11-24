
```c
for ( ...; pointer <= array + n; ... )
```

```c
// Function to sum the elements of an integer array Ver. 2
#include <stdio.h>

int arraySum (int *array, const int n)
{
    int sum = 0;
    int * const arrayEnd = array + n;

    for ( ; array < arrayEnd; ++array )
        sum += *array;

    return sum;
}

int main (void)
{
    int arraySum (int *array, const int n);
    int values[10] = { 3, 7, -9, 3, 6, -1, 7, 9, 1, -5 };

    printf ("The sum is %i\n", arraySum (values, 10));

    return 0;
}
```

```c
void copyString (char to[], char from[])
{
    int i;

    for ( i = 0; from[i] != '\0'; ++i )
        to[i] = from[i];

    to[i] = '\0';
}
```

```c
#include <stdio.h>

void copyString (char *to, char *from)
{
    for ( ; *from != '\0'; ++from, ++to )
        *to = *from;

    *to = '\0';
}

int main (void)
{
    void copyString (char *to, char *from);
    char string1[] = "A string to be copied.";
    char string2[50];

    copyString (string2, string1);
    printf ("%s\n", string2);

    copyString (string2, "So is this.");
    printf ("%s\n", string2);

    return 0;
}
```

```
A string to be copied.
So is this.
```

```c
copyString (string2, "So is this.");
```

```c
textPtr = "A character string.";
```

```c
text = "This is not valid.";
```

```c
char text[80] = "This is okay.";
```

```c
char *text = "This is okay.";
```

```c
char *days[] =
{ "Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday" };
```

```c
// Function to copy one string to another. Pointer Ver. 2

#include <stdio.h>

void copyString (char *to, char *from)
{
    while ( *from )
        *to++ = *from++;

    *to = '\0';
}

int main (void)
{
    void copyString (char *to, char *from);
    char string1[] = "A string to be copied.";
    char string2[50];

    copyString (string2, string1);
    printf ("%s\n", string2);

    copyString (string2, "So is this.");
    printf ("%s\n", string2);

    return 0;
}
```

```
A string to be copied.
So is this.
```

```c
// Function to count the characters in a string - Pointer version

#include <stdio.h>

int stringLength (const char *string)
{
    const char *cptr = string;

    while ( *cptr )
        ++cptr;
    return cptr - string;
}

int main (void)
{
    int stringLength (const char *string);

    printf ("%i ", stringLength ("stringLength test"));
    printf ("%i ", stringLength (""));
    printf ("%i\n", stringLength ("complete"));

    return 0;
}
```

```c
char *message = "Programming in C is fun\n";
char message2[] = "You said it\n";
char *format = "x = %i\n";
int x = 100;
```

```c
/* set 1 */
printf ("Programming in C is fun\n");
printf ("%s", "Programming in C is fun\n");
printf ("%s", message);
printf (message);
```

```c
/* set 2 */
printf ("You said it\n");
printf ("%s", message2);
printf (message2);
printf ("%s", &message2[0]);
```

```c
/* set 3 */
printf ("said it\n");
printf (message2 + 4);
printf ("%s", message2 + 4);
printf ("%s", &message2[4]);
```

```c
/* set 4 */
printf ("x = %i\n", x);
printf (format, x);
```

| b1 | b2 | b1 & b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

| w1 | 00000000000011001 | 25 |
|---|---|---|
| w2 | 00000000001001101 | & 77 |
| w3 | 00000000000001001 | 9 |

```c
// Program to demonstrate the bitwise AND operator
#include <stdio.h>

int main (void)
{
    unsigned int  word1 = 077u, word2 = 0150u, word3 = 0210u;

    printf ("%o ", word1 & word2);
    printf ("%o ", word1 & word1);
    printf ("%o ", word1 & word2 & word3);
    printf ("%o\n", word1 & 1);

    return 0;
}
```

| word1 | ... | 000 | 111 | 111 | 077 |
|---|---|---|---|---|---|
| word2 | ... | 001 | 101 | 000 | & 0150 |
| ... | ... | 000 | 101 | 000 | 050 |

| b1 | b2 | b1 \| b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

| | ... | | | | |
|---|---|---|---|---|---|
| w1 | ... | 100 | 011 | 001 | 0431 |
| w2 | ... | 001 | 101 | 010 | 0152 |
| ... | 101 | 111 | 011 | | 0573 |

| b1 | b2 | b1 ^ b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

| | | | | | | |
|---|---|---|---|---|---|---|
| w1 | ... | 101 | 011 | 110 | | 0536 |
| w2 | ... | 010 | 110 | 110 | ^ | 0266 |
| | | ... | 111 | 101 | 000 | | 0750 |

| w1 | 1 | 010 | 010 | 100 | 101 | 111 | 0122457 |
|---|---|---|---|---|---|---|---|
| ~w1 | 0 | 101 | 101 | 011 | 010 | 000 | 0055320 |

```c
/* Program to illustrate bitwise operators */
#include <stdio.h>

int main (void)
{
    unsigned int w1 = 0525u, w2 = 0707u, w3 = 0122u;

    printf ("%o %o %o\n", w1 & w2, w1 | w2, w1 ^ w2);
    printf ("%o %o %o\n", ~w1, ~w2, ~w3);
    printf ("%o %o %o %o %o\n", w1 ^ w1, w1 & ~w2, w1 | w2 | w3);
    printf ("%o %o\n", w1 | w2 & w3, w1 | w2 & ~w3);
    printf ("%o %o\n", ~(~w1 & ~w2), ~(~w1 | ~w2));

    w1 ^= w2;
    w2 ^= w1;
    w1 ^= w2;

    printf ("w1 = %o, w2 = %o\n", w1, w2);

    return 0;
}
```

```
505 727 222
37777777252 37777777070 37777777655
0 20 727
527 725
727 505
w1 = 707, w2 = 525
```

```
w1 .... 000 011 03
w1 << 1 .... 000 110 06
```

```
w1 ... 000 110 06
w1 << 1 ... 001 100 014
```

```
w1   1111 0111 0111 0111 1110 1110 0010 0010   F777EE22

w1 >> 1 0111 1011 1011 1011 1111 0111 0001 0001   7BBBF711
```

```c
// Function to shift an unsigned int left if
// the count is positive, and right if negative

#include <stdio.h>

unsigned int shift (unsigned int value, int n)
{
    if ( n > 0 )     // left shift
        value <<= n;
    else             // right shift
        value >>= -n;

    return value;
}

int main (void)
{
    unsigned int  w1 = 0177777u, w2 = 0444u;
    unsigned int shift (unsigned int value, int n);

    printf ("%o\t%o\n", shift (w1, 5), w1 << 5);
    printf ("%o\t%o\n", shift (w1, -6), w1 >> 6);
    printf ("%o\t%o\n", shift (w2, 0), w2 >> 0);
    printf ("%o\n", shift (shift (w1, -3), 3));

    return 0;
}
```

```c
// Program to illustrate rotation of integers
#include <stdio.h>

int main (void)
{
    unsigned int   w1 = 0xabcdef00u, w2 = 0xfff11122u;
    unsigned int   rotate (unsigned int value, int n);

    printf ("%x\n", rotate (w1, 8));
    printf ("%x\n", rotate (w1, -16));
    printf ("%x\n", rotate (w2, 4));
    printf ("%x\n", rotate (w2, -2));
    printf ("%x\n", rotate (w1, 0));
    printf ("%x\n", rotate (w1, 44));

    return 0;
}
```

```c
// Function to rotate an unsigned int left or right
unsigned int rotate (unsigned int value, int n)
{
    unsigned int result, bits;

    // scale down the shift count to a defined range

    if ( n > 0 )
        n = n % 32;
    else
        n = -(-n % 32);

    if ( n == 0 )
        result = value;
    else if ( n > 0 ) {     // left rotate
        bits = value >> (32 - n);
        result = value << n | bits;
    }
    else {                  // right rotate
        n = -n;
        bits = value << (32 - n);
        result = value >> n | bits;
    }

    return result;
}
```

```c
packed_data = (packed_data & ~(0xff << 18)) | ((n & 0xff) << 18);
```

```c
n = (packed_data >> 18) & 0xff;
```

```c
struct packed_struct
{
    unsigned int :3;
    unsigned int f1:1;
    unsigned int f2:1;
    unsigned int f3:1;
    unsigned int type:8;
    unsigned int index:18;
};
```

```c
struct packed_struct packed_data;
```

```c
i = packed_data.index / 5 + 1;
```

```c
struct packed_struct
{
    unsigned int index:9;
    unsigned int type:4;
    unsigned int f3:1;
    unsigned int f2:1;
    unsigned int f1:1;
    unsigned int :3;
};
```

```c
struct table_entry
{
    int             count;
    char            c;
    unsigned int    f1:1;
    unsigned int    f2:1;
};
```

```c
bitpat_search (source, pattern, n)
```
