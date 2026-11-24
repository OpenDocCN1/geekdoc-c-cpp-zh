We have initialized *wp while declaring it as a pointer to a character. The compiler will not normally accept such initialization, but makes an exception for strings, since there is no anomaly as to whether the initialization is for the value or the address, as a string cannot be an address, unlike an integer.

Note the statements in the function. The address as well as n are incremented when the *w is not NULL. NULL indicates end of string since NULL will be appended to all the strings. When w points to NULL, there will be no further increment of w as well as n. Therefore, n indicates the length of the string wp; n is returned to the main function. You will notice that just by incrementing the address, we can scan the string.

The same program to find length of string is modified and shown below:

```
/*Example E12x8- alternate method
to find the length of a string*/
#include <stdio.h>
int main()
{
 int wlength;
 char *wp="shri durgaya namaha";
 int wlen(char *wp);
 wlength=wlen(wp);
 printf("length of the word=%d",wlength);
}
/*function to find length*/
int wlen(char *w)
{
 char *p = w;
 while(*p!='\0')
 p++;
 return p-w;
}
```

You get the same result.

Here, the address w is assigned to p through the assignment and declaration statement in the called function. Hence, p also points to the same string that is p points to the first character in the word. When p points to the first character or 0th element p is incremented to the 1st location. When p points to the (n-1)th element, p is incremented to nth location. Here, only p is incremented, not w. It continues to point to the 0th location. Therefore at the time of termination of while loop, p will point to the location corresponding to NULL. Thus p - w, i.e., the difference in addresses that is equal to the number of characters in wp, is returned to the main function and printed there.

# CASE STUDY: To Print a Substring

Let us write a function to print a substring of given length and starting position. This is illustrated in Example E12x9.