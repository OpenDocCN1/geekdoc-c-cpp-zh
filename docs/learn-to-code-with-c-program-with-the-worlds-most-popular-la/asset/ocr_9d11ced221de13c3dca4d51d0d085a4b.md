A better approach is to read each line the user enters into a buffer string, and then use sscanf to read values from that string. The C library function fgets is useful for this. Have a look at this example:

```
#include <stdio.h>
void main (void) {
char input[256], name[256]; int age;
printf ( "What is your name, user?\n"); fgets (input, 256, stdin);
sscanf (input, " %s", name);
printf ( "Hello, %s. How old are you?\n", name); while (1)
{
fgets (input, 256, stdin);
if (sscanf (input, " %d", &age) == 1) break; printf ("I don't recognise that as an age - try again!\n");
}
printf ( "Well, %s, you look young for %d...\n"
, name, age); }
```

fgets takes three arguments. The first is the buffer into which it should store the input The second is the maximum number of bytes it will write into that buffer; this is useful to prevent the overflow situation mentioned above. Finally, it takes an argument telling it where to read from; in this case, this is set to stdin (short for ‘standard input’), which tells it to read from the console.

So each time we ask the user for input, we use fgets to read up to 256 characters of whatever they type (up to the point at which they press the enter key), and we then use sscanf to interpret it. Additionally, when asking for the user’s age, we use the value returned bysscanf (described in the previous chapter) to check that the user has entered what you expect, and loop until they give a valid answer. You can use this method to interpret pretty much anything a user types, and to safely handle all the cases where they type something unexpected!