just the string "iTunes" is stored inside the string array because the blank space after the word scanf() terminates the string. If the scanf() call is executed again, this time the string "playlist" is stored inside the string array because the scanf() function always continues scanning from the most recent character that was read in.

The scanf() function automatically terminates the string that is read in with a null character. So, execution of the preceding scanf() call with the line of text

Click here to view code image

abcdefghijklmnopqrstuvwxyz

causes the entire lowercase alphabet to be stored in the first 26 locations of the string array with string [26] automatically set to the null character. If s1, s2, and s3 are defined to be character arrays of appropriate sizes, execution of the statement

Click here to view code image

```
scanf ("%s%s%s", s1, s2, s3);
```

with the line of text

mobile app development

results in the assignment of the string "mobile" to s1, "app" to s2, and "development" to s3. If the following line of text is typed instead:

tablet computer

it results in the assignment of the string "tablet" to s1, and "computer" to s2. Because no further characters appear on the line, the scanf() function then waits for more input to be entered.

In Program 9.5, scanf() is used to read three character strings.

# Program 9.5 Reading Strings with scanf()

Click here to view code image

```
// Program to illustrate the %s scanf format characters

#include <stdio.h>

int main (void)
{
    char s1[81], s2[81], s3[81];

    printf ("Enter text:\n");
```