# Operator overloading

As you can see from the first section of Table 3-1, the <string> library redefines several of the standard operators using an extremely powerful C++ feature called operator overloading, which redefines the behavior of operators depending on the types of their operands. In the <string> library, the most important overloaded operator is the + sign. When + is applied to numbers, it performs addition. When + is applied to strings, it performs concatenation, which is just a fancy word for joining the two strings together end to end.

You can also use the shorthand += form to concatenate new text to the end of an existing string. Both the + and += operators allow concatenation of strings or single characters, as illustrated by the following example, which sets the string variable str to the string "abcd":

```
string str = "abc";
str += 'd';
```

Those of you who are familiar with Java may expect the + operator to support values of other types by converting those values to strings and then concatenating them together. That feature is not available in C++, which treats any attempt to use the + operator with incompatible operands as an error.

C++ also overloads the relational operators so that you can compare string values much more conveniently than you can in many other languages, including C and Java. Like this example, you can check to see whether the value of str is equal to "quit":

```
if (str == "quit") . . .
```

The relational operators compare strings using lexicographic order, which is the order defined by the underlying ASCII codes. Lexicographic order means that case is significant, so "abc" is not equal to "ABC".

# Selecting characters from a string

In C++, positions within a string are numbered starting from 0. For example, the characters in the string "hello, world" are numbered as in the following diagram:

| h | e | l | l | o | , |   | w | o | r | l | d |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10| 11|

The position number written underneath each character is called its index.

The <string> library offers two different mechanisms for selecting individual characters from a string. One approach is to supply the index inside square brackets