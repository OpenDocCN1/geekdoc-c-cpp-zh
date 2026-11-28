```
```
    12        right_now->tm_mon,
    13        right_now->tm_mday,
    14        right_now->tm_hour,
    15        right_now->tm_min );
    16
    17        return(0);
    18    }
    19
    20
```
```

The local time function at line 10 fills a structure with interesting information about the current time. The structure is declared at line 7. It is a pointer variable, which you’ll learn about in a later chapter. The local function uses the current time value obtained at line 9. This fills the structure ‘`right_now`.’

Some of that information available in the structure is displayed in the `printf` statement starting at line 11. We’ve split up the arguments on separate lines to make them more readable. But lines 12 to 15 are really a single statement. The C language does not let any extra spaces in there bother it. Four values are accessed from the `right_now` structure: the month, the day of the month, the hour, and minutes. These are all members of the `right_now` structure.

You see that the period structure member operator isn’t used here. The ‘`->`’ is the member operator used for structure pointer variables. Build and run the code. Now you may notice that the month value is off. That is because C starts counting at `zero`, and the first month of the year—January—is month `zero`.

You can fix this code by adding `1` to the value return from the `right_now` structure. Other adjustments can be made as well. For example, if the current time is less than 10 minutes after the hour, then it appears as a single digit. Fix that by adding ‘`02`’ to the `%d` placeholder. This argument increases the output width of the integer to two places. Plus it’ll prefix a `zero` when the output is only one digit long.

```
```
    1    #include <stdio.h>
    2    #include <time.h>
    3
    4    int main()
    5    {
    6        time_t now;
    7        struct tm *right_now;
    8
    9        time(&now);
    10       right_now = localtime(&now);
    11       printf("Today is %d/%0d at %d:%02d\n",
    12              right_now->tm_mon+1,
    13              right_now->tm_mday,
    14              right_now->tm_hour,
    15              right_now->tm_min );
    16
    17       return(0);
    18   }
```
```