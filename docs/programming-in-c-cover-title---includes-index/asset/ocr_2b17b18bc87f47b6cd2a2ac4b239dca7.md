```
printf("Size of string is %d"strlen(str));
}
```

The given piece of code on execution outputs:

Size of string is 6

# **Character sequences like \n are interpreted at the compile time.**

When a backslash and an ad-ditional character appear in a character constant or a string literal constant, they are immediately translated into a single new line character, i.e. one token. Similar translations also occur for other character escape sequences like \n, \b, \v, etc. Hence, the string literal constant "ab\n\t\vd" has six characters namely ‘a’, ‘b','\n', '\t', '\v', i.e. new line char-acter, \t, i.e. tab character, ‘b’ and ‘d’.

# 14. Consider the following piece of code:

```
main()
{
 char str[10];
 gets(str);
 printf("Size of string is %d"strlen(str));
}
```

What would the output of the mentioned piece of code be, if the user entered the same string as in the previ-ous question, i.e. “ab\n\t\vd”?

On execution of the code, if the user enters the string “ab\n\t\vd”, the output of the code would be:

Size of string is 8

# **The output of this code is different from the output of the previous question because of the fact that when strings are taken from the user or read from a file at the run time, no interpretation of character sequences like \n, \t etc. is performed. \n and \t are treated as separate characters and are not transformed into single characters.**

Hence, the string “ab\n\t\vd” entered by the user at the run time has eight characters namely ‘a’, ‘b','\n', '\t', '\v', 'c' and ‘d’.

# 15. Consider the following piece of code:

```
main()
{
 char str1[20],str2[20];
 printf("This code demonstrates two different ways to read strings\n");
 printf("Enter string 1\n");
 scanf("%s",str1);
 printf("Enter string 2\n");
 gets(str2);
 printf("\nThe strings entered were\n");
 puts(str1);
 puts(str2);
}
```

On execution, the code does not use the prompt to enter string 2 and directly starts printing the strings.

Why?

The reason behind this behavior can be understood by learning how input and output are done in C. All the input and output in C are done with streams. A stream can be thought of as a buffer from which a sequence of data elements is made available during input or to which a sequence of data elements is written during output. The figure shown below depicts how input and output are done by means of input and output streams.