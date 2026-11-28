```
```
3
4      int main()
5      {
6          char input[64];         /* 63 characters plus null */
7          int len;
8
9          printf("Instructions: ");
10         fgets(input, 64, stdin);
11         len = strlen(input);
12         printf("You typed %d characters of instructions.\n", len);
13
14         return(0);
15     }
```
```

Input is fetched by using the $fgets$ function, and then it is stored in an input buffer. Afterwards, the $strlen$ function fetches the length of the string. The next statement displays the result. Build and run the code.

Keep in mind that strings in C end with a null character. Storage must be allocated for that extra character. The program generates the character, but you must provide room for it in the input buffer. The $strlen$ function does not count that null character when it measures the string's length. Now take a look at the code example below:

```
```
1    #include <stdio.h>
2
3    int main()
4    {
5        char first[] = "I would like to go ";
6        char second[] = "from here to there\n";
7
8        return(0);
9    }
10
```
```

# Strcat / Concatenation

This is only partial code. We're going to figure out how to stick these two strings—$first$ and $second$—together to make another new string. In many programming languages, the addition operator does the trick. For example, some programming languages might write the code this way to connect the two strings together to make a new string:

```
```
1    #include <stdio.h>
```
```