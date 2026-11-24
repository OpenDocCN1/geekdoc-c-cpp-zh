which contains external declarations for these functions.

Since C won't let us compare entire arrays, either, we must call a function to do that, too. The standard library's **strcmp** function compares two strings, and returns 0 if they are identical, or a negative number if the first string is alphabetically “less than” the second string, or a positive number if the first string is “greater.” (Roughly speaking, what it means for one string to be “less than” another is that it would come first in a dictionary or telephone book, although there are a few anomalies.) Here is an example: char string3[] = "this is";

```
```c
char string4[] = "a test";
if(strcmp(string3, string4) == 0)
    printf("strings are equal\\n");
else printf("strings are different\\n");
```
```

This code fragment will print “strings are different”. Notice that **strcmp** does not return a Boolean, true/false, zero/nonzero answer, so it’s not a good idea to write something like

```
```c
if(strcmp(string3, string4))
```
```

...

because it will behave backwards from what you might reasonably expect. (Nevertheless, if you start reading other people's code, you're likely to come across conditionals like if(strcmp(a, b)) or even if(!strcmp(a, b)). The first does something if the strings are unequal; the second does something if they're equal. You can read these more easily if you pretend for a moment that **strcmp**'s name were **strdiff**, instead.)

Another standard library function is **strcat**, which concatenates strings. It does not concatenate two strings together and give you a third, new string; what it really does is append one string onto the end of another. (If it gave you a new string, it would have to allocate memory for it somewhere, and the standard library string functions generally never do that for you automatically.) Here's an example: