Similarly, we see in the second and the third rows that output of the same variable can vary when different type specifiers are used. In the third row, the type specifier is %s. It is used to print strings. The argument is exactly a string wrapped by double quotation marks.

# Example 4.7 Using escape characters

We can learn the roles of escape characters by using formatted output function printf(). The program is as follows:

```
1 //Using escape characters
2 #include <stdio.h>
3
4 int main(void)
5 {
6   char a,b,c;
7   a='n';
8   b='e';
9   c='\167'; //Octal number 167 stands for character 'w'
10 printf("%c%c%c\n",a,b,c); //Output as character
11 printf("%c\t%c\t%c\n",a,b,c); //Jump to next field after a character
12 printf("%c\v%c\v%c\n",a,b,c); //Jump to next line after a character
13 return 0;
14 }
```

The output is as follows:

```
new
n\te\tw
w
```

Note: \t is an escape character used to advance the cursor to the next field horizontally. Each field takes up eight columns.

# 4.3 Data input

There are two types of data input functions in C: character input functions and formatted input functions. They are all declared in the standard input/output header file as shown in Figure 4.17.

| Data input function | Character input function | |
|---|---|---|
| | Formatted input function | Include the standard input/output header file #include <stdio.h> |

Figure 4.17: Data input function.