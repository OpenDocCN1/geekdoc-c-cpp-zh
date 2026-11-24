# Exercise Questions

# Conceptual Questions and Answers

+   1. What is a null character?

A character constant with an ASCII value of zero is known as the null character and is written as ‘\0’.

+   2. What is a character string literal constant? How is it written and stored in the memory?

> Backward Reference: Refer Section 6.2 for a description on character string literal constants.

+   3. What can the maximum number of characters in a character literal constant be?

The character constant can be one (e.g. ‘k’) or two (e.g. ‘\n’) characters long. Hence, the maximum number of characters in a character literal constant can be two.

+   4. What would be the size of the following arrays:
+   char str1[]="Hello";
+   char str2[]={'H','e','l','l','o'};

The character array str1 is initialized with a character string literal constant "Hello". Since a character string literal constant is terminated by a null character ‘\0’, the contents stored in the character array str1 will be (say array is allocated at 2000):

| Memory addresses | str1 -> | H | e | l | l | o | \0 |
|---|---|---|---|---|---|---|---|
| | 2000 | 2001 | 2002 | 2003 | 2004 | 2005 |

The character array str2 is initialized with the five initializers in the initialization list. Hence, the contents of str2 will be (say array is allocated at 4000):

| Memory addresses | str2 -> | H | e | l | l | o |
|---|---|---|---|---|---|---|
| | 4000 | 4001 | 4002 | 4003 | 4004 |

Therefore, the size of array str1 is 6 and that of str2 is 5.

+   5. What are the different ways to print character arrays?

The following code illustrates four different ways to print character arrays:

```
main()
{
    char character_array[]="Example";
    int i;
    printf("%s\n",character_array); // <- Way 1
    printf("%s\n\n",character_array); // <- Way 2
    puts(character_array); // <- Way 3
    for(i=0;character_array[i]!='\0';i++)
        printf("%c",character_array[i]); // <- Way 4
}
```

In way 1, the character array is printed without using any format specifier. The first argument of the printf function must be of type const char* and the array name character_array is implicitly