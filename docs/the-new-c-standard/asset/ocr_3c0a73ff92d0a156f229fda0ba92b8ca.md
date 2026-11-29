In both the source and execution basic character sets, the value of each character after 0 in the above list of decimal digits shall be one greater than the value of the previous.

# Commentary

This is a requirement on the implementation. The Committee realized that a large number of existing programs depended on this statement being true. It is certainly true for the two major character sets used in the English-speaking world, ASCII, EBCDIC, and all of the human language digit encodings specified in Unicode, see Table ?97.1. The Committee thus saw fit to bless this usage.
Not only is it possible to perform relational comparisons on the digit characters (e.g. ‘0’<‘1’ is always true) but arithmetic operations can also be performed (e.g., ‘0’+1 == ‘1’). A similar statement for the alphabetic characters cannot be made because it would not be true for at least one character set in common use (e.g., EBCDIC).

# C++

The above wording has been proposed as the response to C++ DR #173.

# Other Languages

Most languages that have not recently had their specifications updated do not specify any representational properties for the values of their execution character sets. Java specifies the use of the Unicode character set (newer versions of the language specify newer versions of the Unicode Standard; all of which are the same as ASCII for their first 128 values), so this statement also holds true. Ada specifies the subset of ISO 10646 known as the Basic Multilingual Plane (the original language standard specified ISO 646).

# Coding Guidelines

This requirement on an implementation provides a guarantee of representation information that developers can make use of (e.g., in relational comparisons, see Table ?66.3). The following are suggested wordings for deviations from the guideline recommendation dealing with making use of representation information.

# Dev ?69.1

An integer character constant denoting a digit character may appear in the visible source as the operand of an additive operator.

# Example

```
```c
1 #include <stdio.h>
2
3 extern char c_glob = '4';
4
5 int main(void)
6 {
7   if ('0' + 3 == '3')
8     printf("Sentence 221 is TRUE\n");
9
10  if (c_glob < '5')
11    printf("Sentence 221 may be TRUE\n");
12  if (c_glob < 53) /* '5' is 53 in ASCII */
13    printf("Sentence 221 does not apply\n");
14 }
```
```

In source files, there shall be some way of indicating the end of each line of text;