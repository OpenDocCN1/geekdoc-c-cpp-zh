| Label | Address | Value |
| :--- | :--- | :--- |
| ca[0] | 400 | |
| ca[1] | 401 | |
| ca[2] | 402 | 8 |
| cp | 403–406 | 400 |
| ia[0] | 407–410 | |
| ia[1] | 411–414 | |
| ia[2] | 415–418 | 33 |
| ip | 419–422 | 407 |

Notice that using pointer arithmetic, the offsets match the indices of the arrays. This is the whole point. Pointers and arrays can be used interchangeably; in fact, they are often the same thing. This concept is discussed more in the next section.

# 4.2 • Using Pointers

Pointers are a difficult tool to master. They are the source of many coding errors and bugs, leading to a number of flaws and security problems. Why then do we use them? This section discusses some of the most common reasons for using pointers.

# 4.2.1 Passing Values Back from a Function

The most common reason for using pointers is to pass values back from a function. Consider the following program:

```
#include <stdio.h>

int division(int numerator, int denominator,
    int *dividend, int *remainder)
{
    printf("address stored in dividend: %u\n",dividend);
    printf("address stored in remainder: %u\n",remainder);
    if (denominator == 0)
    {
        return(0);
    }
    *dividend=numerator/denominator;
    *remainder=numerator%denominator;
```