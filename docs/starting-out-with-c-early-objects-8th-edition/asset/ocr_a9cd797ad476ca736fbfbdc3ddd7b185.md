# Figure 2-6

| S | e | b | a | s | t | i | a | n | \0 |
|---|---|---|---|---|---|---|---|---|---|
| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] | [8] | [9] |

First, notice that the characters in the string are stored in consecutive memory locations. Second, notice that the quotation marks are not stored with the string. They simply mark the beginning and end of the string in your source code. Finally, notice the very last byte of the string. It contains the null terminator, which is represented by the \0 character. The addition of this last byte means that although the string "sebastian" is 9 characters long, it occupies 10 bytes of memory.

The null terminator is another example of something that sits quietly in the background. It doesn’t print on the screen when you display a string, but nevertheless, it is there silently doing its job.

> NOTE: C++ automatically places the null terminator at the end of string literals.

Now let’s compare the way character and string literals are stored. Suppose you have the literals 'A' and "A" in a program. Figure 2-7 depicts their internal storage.

# Figure 2-7

| 'A' is stored as | A |
| "A" is stored as | A | \0 |

As you can see, 'A' is a 1-byte element and "A" is a 2-byte element. Since characters are really stored as ASCII codes, Figure 2-8 shows what is actually being stored in memory.

# Figure 2-8

| 'A' is stored as | 65 |
| "A" is stored as | 65 | 0 |

Because a char variable can only hold a single character, it can be assigned the character 'A', but not the string "A".

```
char letterOne = 'A';     // This will work.
char letterTwo = "A";     // This will NOT work!
```

You have learned that some strings look like a single character but really aren’t. It is also possible to have a character that looks like a string. An example is the newline character, \n. Although it is represented by two characters, a slash and an n, it is internally represented as one character. In fact, all escape sequences, internally, are just 1 byte.