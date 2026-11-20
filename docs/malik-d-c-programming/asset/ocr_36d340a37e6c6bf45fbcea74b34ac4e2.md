To use these functions, the program must include the header file cstring via the include statement. That is, the following statement must be included in the program:

```
#include <cstring>
```

# String Comparison

In C++, C-strings are compared character by character using the system's collating sequence. Let us assume that you use the ASCII character set.

+   1. The C-string "Air" is less than the C-string "Boat" because the first character of "Air" is less than the first character of "Boat".
+   2. The C-string "Air" is less than the C-string "Ann" because the first characters of both strings are the same, but the second character 'i' of "Air" is less than the second character 'n' of "Ann".
+   3. The C-string "Bill" is less than the C-string "Billy" because the first four characters of "Bill" and "Billy" are the same, but the fifth character of "Bill", which is '\0' (the null character), is less than the fifth character of "Billy", which is 'y'. (Recall that C-strings in C++ are null terminated.)
+   4. The C-string "Hello" is less than "hello" because the first character 'H' of the C-string "Hello" is less than the first character 'h' of the C-string "hello".

As you can see, the function strcmp compares its first C-string argument with its second C-string argument character by character.

# EXAMPLE 8-10

Suppose you have the following statements:

```
char studentName[21];
char myname[16];
char yourname[16];
```

The following statements show how string functions work:

| Statement | Effect |
|---|---|
| strcpy (myname, "John Robinson"); | myname = "John Robinson" |
| strlen("John Robinson"); | Returns 13, the length of the string "John Robinson" |
| int len; | |
| len = strlen("Sunny Day"); | Stores 9 into len |