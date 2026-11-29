# Other Languages

A number of languages designed since C have followed its example in offering support for escape sequences. Java does not support the escape sequence \?, or hexadecimal characters.

# Common Implementations

Some implementations treat a backslash character followed by any character not in the preceding list as representing the following character only.

# Coding Guidelines

Experience has shown that it is easy for readers to be confused by the character sequences \' and \\ when they occur among other integer character constants. However, a guideline recommendation telling developers to be careful serves no useful purpose.

What purpose does having a character constant containing an octal or hexadecimal escape sequence in the source serve? Since the type of an integer character constant is int, not char, an integer constant with the same value could appear in every context that an integer character constant could appear, with no loss of character set independence (because there was none in the first place).

One reason for using quotes, even around a hexadecimal or octal escape sequence, is to maintain the semantic associations, in a readers head, of dealing with a character value. Although integer character constants have type int, experience suggests that developers tend to think of them in terms of a character type. When comprehending code dealing with objects having character types, an initializer, for instance, containing other character constants, or values having semantic associations with character sets, a reader's current frame of mind is likely to be character based not integer based. The presence of a value between single-quotes is perhaps sufficient to maintain a frame of mind associated with character, not integer, values (i.e., there are no costs associated with a cognitive switch).

Another reason for use of an escape sequence in a character constant is portability to C++, where the type of an integer character constant is char, not int. In this case use of an integer constant would not be equivalent (particularly if the constant was an argument to an overloaded function).

The character sequence \? is needed when sequences of the ? character occur together and a trigraph is not intended.

# Example

```
#include <stdio.h>

#define TRUE ('/'/'/')
#define FALSE ('~'~')

int main(void)
{
    printf("%d\n%s\n", '\'','"'); // confusing ");
}
```

872 The double-quote " and question-mark ? are representable either by themselves or by the escape sequences \" and \?, respectively, but the single-quote ' and the backslash \\ shall be represented, respectively, by the escape sequences \' and \\.

# Commentary

The sequence \\ is only mapped once; that is, the sequence \\\\ represents the two characters \\, not the single character \.

# Other Languages

To represent the character constant delimiter Pascal uses the convention of two delimiters immediately adjacent to each other (e.g., "" represents the character single-quote).