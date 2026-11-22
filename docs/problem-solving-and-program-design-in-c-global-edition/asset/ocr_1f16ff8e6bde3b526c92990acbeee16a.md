not modified by it, we do not even need to copy the substring containing all but
the first letter of str.

Our implementation of function count at the bottom of Fig. 9.4 simply calls
count with ch and &str[1] as its arguments. Therefore, the string processed in the
next call to function count will be the substring starting at position 1 of the string
in the previous call. Figure 9.4 shows a main function that calls count after reading
in a string to process and a target character to count. A sample run is also shown.

In our first example, we saw how a recursive multiply function broke a size n
multiplication problem into n size 1 addition problems. Similarly, the effect of our
recursive count function is to split the problem of analyzing a length n string into n
problems of comparing single characters.

# FIGURE 9.4 Counting Occurrences of a Character in a String

```
/*
* Counting occurrences of a letter in a string.
*/
#include <stdio.h>

int count(char ch, const char *str);

int
main(void)
{
char str[80]; /* string to be processed */
char target; /* character counted */
int my_count;

printf("Enter up to 79 characters.\n");
gets(str); /* read in the string */

printf("Enter the character you want to count: ");
scanf("%c", &target);

my_count = count(target, str);
printf("The number of occurrences of %c in\n%s\nis %d\n",
target, str, my_count);
}
```