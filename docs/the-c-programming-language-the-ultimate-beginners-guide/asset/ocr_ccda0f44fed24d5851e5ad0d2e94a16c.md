# **Strcmp / String compare**

Another popular string function compares two strings. The code below uses the *strcmp*, or string compare function to compare two strings:

```
1	#include <stdio.h>
2	#include <string.h>
3	
4	int main()
5	{
6	    char password[9];
7	    int compare;
8	
9	    printf("Enter your password: ");
10	    scanf("%8s",password);
11	    compare = strcmp(password,"secret");
12	    if( compare == 0 )
13	        puts("You have been granted access!");
14	    else
15	        puts("Intruder alert!");
16	
17	    return(0);
18	}
19	
```

The value returned is zero when both strings are the same. This is one of those weird times when zero actually means true. Values less than or greater than zero indicate incorrect matches. You’ll also notice that the *scanf* function limits input only up to eight characters. The input matches the eight character limitation on the buffer. The buffer is nine characters to account for the null character at the end of the string. Build and run the code.

Now, try a few passwords before you try the real one, which is "*secret*". Also, this code doesn’t need the compare variable. You can remove it. Delete it twice from the code and replace it with a function directly. Place the strcmp function inside of the *if* statement like so:

```
1	#include <stdio.h>
2	#include <string.h>
3	
4	int main()
5	{

```