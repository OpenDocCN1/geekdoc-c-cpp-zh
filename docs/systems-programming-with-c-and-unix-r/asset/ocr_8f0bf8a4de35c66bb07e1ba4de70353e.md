```
int length;
char s[6];
s[0]='S'; s[1]='u'; s[2]='o'; s[3]='\0';
length=0;
while (s[length] != '\0')
    length++;
```

The memory map during execution of this code may be written as:

| Label | Address | Value |
| :--- | :--- | :--- |
| length | 400-403 | ? |
| s[0] | 404 | 'S' |
| s[1] | 405 | 'u' |
| s[2] | 406 | 'o' |
| s[3] | 407 | '\0' |
| s[4] | 408 | |
| s[5] | 409 | |

Notice how the '\0' value is used to control the calculation. Upon reaching it, the calculation ends. This type of value is sometimes called a *sentinel* or a flag. The value of a sentinel is not intended to be used in a computation; rather, it is intended to terminate the processing of a list of data. Sentinels are used in many computational problems besides text processing.

The same calculation can be performed by calling the `strlen()` function:

```
length=strlen(s);
```

It does not save us a lot of code for this one calculation (1 line versus 3 lines of code). However, after having written code for the same calculation a few hundred (or thousand) times, the savings add up. In addition, calling the same function prevents accidentally inserting an error into the calculation. Even experienced programmers can make mistakes, and the benefit of using proven code can save the time it takes to track down bugs.

# 3.3.2 String Compare: strcmp()

Suppose we wish to compare two strings to determine if they are the same. Further, if they are different, we desire to know which string first reaches an index having a value less then the same index in the other string. For example: