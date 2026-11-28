
| t[2] | 410 | 'e' |
| t[3] | 411 | '\0' |

Notice that the loop will not copy the `'\0'` character. It must be added to the new string separately after the loop is completed. This is a common programming mistake. Without the `'\0'` character, any processing of the new string will be erroneous. Any code or function processing that string will continue until it finds a zero byte somewhere in memory (which could cause a crash or other problem).

The same calculation can be performed by calling the `strcpy()` function:

```
strcpy(t,s);
```

The source string comes second in the argument list; the destination string comes first.

## 3.3.4 String Concatenate: strcat()

Suppose we wish to append a string (the addendum) to the end of another string (the original). For example:

| Original | Addendum | Result |
| --- | --- | --- |
| "Hi" | " there" | "Hi there" |
| "Sun" | "ny" | "Sunny" |
| "a" | ".out" | "a.out" |

We can concatenate two strings using the following code:

```
int i,j;
char s[8],t[4];
s[0]='S'; s[1]='u'; s[2]='\0';
t[0]='s'; t[1]='a'; t[2]='n'; t[3]='\0';
i=strlen(s);
j=0;
while ( t[j] != '\0' )
{
    s[i+j]=t[j];
    j++;
}
s[i+j]='\0';
```

The memory map during execution of this code may be written as:

| Label | Address | Value |
| :--- | :--- | :--- |
| i | 400-403 | 2 |
| j | 404-407 | 3 |
| s[0] | 408 | 'S' |
| s[1] | 409 | 'u' |
| s[2] | 410 | 's' |
| s[3] | 411 | 'a' |
| s[4] | 412 | 'n' |
| s[5] | 413 | 0 |
| s[6] | 414 | |
| s[7] | 415 | |
| t[0] | 416 | 's' |
| t[1] | 417 | 'a' |
| t[2] | 418 | 'n' |
| t[3] | 419 | 0 |

In this example, we make use of another string library function (strlen()) to accomplish the task. It is common to see library functions that make use of other functions (or even other libraries). We will look at this principle in Chapter 8 when we examine libraries in general. In this example, we also had to explicitly add the ‘\0’ character at the end of the result so that the string remains valid for further processing.

The same calculation can be performed by calling the strcat() function:

```
strcat(s, t);
```

The original string comes first in the argument list; the addendum string comes second. The result is placed in the original string variable.

## 3.3.5 String Print: sprintf()

The sprintf() function works just like the printf() function, except that the output “prints” into a string variable. This can be useful for converting numeric data types into ASCII text, or for creating long strings from multiple components.

For example:

```
char a[24];
float f;
int i;
f=3.72;
i=9;
sprintf(a,"Price %f, qty %d",f,i);
printf("%s\n",a);
```

The output of this code is:

Price 3.720000, qty 9

The memory map for this code is revealing: it highlights the difference between text-storage and value-storage of numbers:

| Label | Address | Value | Label | Address | Value |
|---|---|---|---|---|---|
| a[0] | 400 | 'P' | a[13] | 413 | '0' |
| a[1] | 401 | 'r' | a[14] | 414 | '.' |
| a[2] | 402 | 'i' | a[15] | 415 | ',' |
| a[3] | 403 | 'c' | a[16] | 416 | 'q' |
| a[4] | 404 | 'e' | a[17] | 417 | 't' |
| a[5] | 405 | ' ' | a[18] | 418 | 'y' |
| a[6] | 406 | '3' | a[19] | 419 | ' ' |
| a[7] | 407 | '.' | a[20] | 420 | '9' |
| a[8] | 408 | '7' | a[21] | 421 | 0 |
| a[9] | 409 | '2' | a[22] | 422 | |
| a[10] | 410 | '0' | a[23] | 423 | |
| a[11] | 411 | '0' | f | 424-427 | 3.72 |
| a[12] | 412 | '0' | i | 428-431 | 9 |

How many bytes does it take to store each of the numbers as a numeric value (float or int) versus as text?

## 3.3.6 String Functions Example

The following code demonstrates several of the string functions just covered, together in a complete program:

```
#include <stdio.h>    /* for printf(), scanf() */
#include <string.h>   /* for strlen(), strcpy() */
main()
{
char   look[80],test[80];
printf("Look for: ");
scanf("%s",look);
while (1)
{
  printf("Enter a string (0 to quit): ");
  scanf("%s",test);
  if (strcmp(test,"0") == 0)
    break;
  if (strlen(test) < strlen(look))
    printf("%s is too short for %s\n",test,look);
  else if (strcmp(test,look) == 0)
    printf("Found one!\n");
  else if (strncmp(test,look,3) == 0)
    printf("Started the same...\n");
  else
    printf("Not what we're looking for\n");
}
```

Compiling and executing the code, we obtain the following (the text given at each input was selected to demonstrate the various functions):

```
Look for: sun
Enter a string (0 to quit): s
s is too short for sun
Enter a string (0 to quit): sun
Found one!
Enter a string (0 to quit): sunny
Started the same...
Enter a string (0 to quit): sleet
Not what we're looking for
Enter a string (0 to quit): 0
```

The last function call, strncmp(), is a variant on strcmp(). It takes a third argument indicating how many characters (three in this example) are to be compared. If no difference is found between the two strings after that many characters have been compared, then the function returns zero. Otherwise, the strncmp() function works exactly the same as the original strcmp() function. There are similar variants on the strcpy() and strcat() functions, called strncpy() and strncat().

## 3.3.7 Nonlibrary Problems

A naive programmer can become too reliant upon the string library functions. Not every text processing problem is easily solved through use of the library functions. For many problems, individual character processing of string data must be coded. This section demonstrates an example.

Suppose we want to remove all occurrences of the letter ‘a’ from a string, compressing characters to fill any created gaps. For example:

| Original | Result |
| :--- | :--- |
| "Saturday" | "Sturdy" |
| "a ball" | " bill" |

There is no single function within the C standard library that will accomplish this task. Instead, we must write code to process the string at the character level. The following code accomplishes ‘a’-removal:

```
int i, j;
char s[6];
s[0]='a'; s[1]='b'; s[2]='a'; s[3]='c'; s[4]=0;
i=0; j=0;
while (s[i] != 0)
{
    if (s[i] != 'a')
    {
        s[j]=s[i];
        j++;
    }
    i++;
}
s[j]=0;
```

The memory map during execution of this code may be written as:

| Label | Address | Value |
| :--- | :--- | :--- |
| i | 400-403 | 4 |
| j | 404-407 | 2 |
| s[0] | 408 | 'b' |
| s[1] | 409 | 'c' |
| s[2] | 410 | 0 |
| s[3] | 411 | 'c' |
| s[4] | 412 | 0 |
| s[5] | 413 | |

A serious programmer should be well-versed in the common string processing functions of the C standard library and should use them when appropriate. However, any serious programmer must also be able to process strings at the character level, in order to accomplish the given task. Studying the problem at the memory level is often a good approach. Writing out one or two examples in memory, especially those involving the trickiest cases, will often facilitate code design and debugging.

## 3.4 • Command Line Arguments

As discussed in Chapter 1, a command line argument is anything typed at the shell prompt after the name of the program to execute. Command line arguments are typically used to provide information about how the user wishes to run a program. For example:

```
ahoover@video> ls -l -t
drwxr-xr-x  26 ahoover fusion 4096 Jul 20 16:03 ece222/
drwxr-xr-x  7 ahoover 325    4096 Jul 19 17:01 public_html/
drwx------  2 ahoover fusion 4096 Feb 7 14:33 mail/
drwxr-xr-x  3 ahoover fusion 4096 Dec 14 2005 ece854/
drwxr-xr-x  3 ahoover fusion 4096 Dec 14 2005 ece429/
drwxr-xr-x  2 ahoover fusion 4096 Mar 19 2005 ece893/
drwxr-xr-x  3 ahoover fusion 4096 Mar 19 2005 ece468/
drwxr-xr-x  15 ahoover fusion 4096 Dec 14 2005 Projects/
ahoover@video>
```

The command line argument -l tells the program ls to provide a long listing in its output. The command line argument -t causes the output to be sorted according to time last modified. This example shows two command line arguments; it is possible to have any number. They must be separated from each other by one or more spaces.
