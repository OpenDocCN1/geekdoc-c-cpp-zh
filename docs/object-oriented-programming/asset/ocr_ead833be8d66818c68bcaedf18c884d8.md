# Character Literals

In Java, the source code representation of a single character value is called character literal. The character literals in Java are represented by a single character or an escape sequence character enclosed within single quotes. The following code snippet shows some character literals:

```
char letter='A';
char value='y';
char newline='\n';
```

In the preceding code snippet, the character literals A, y, and \n (escape sequence character for a new line) are represented. It is essential to understand that the character literals can also be represented using their Unicode values. These Unicode values are prefixed with \u. The following code snippet shows a character assigned with the Unicode value:

```
char character ='\u004A';
```

In the preceding code snippet, you can see that character J is represented as a Unicode character. You must know that the characters are 16-bit unsigned integers and you must assign only those number literals for characters that fit into the unsigned 16-bit range, that is, 65535. Consider the following code snippet to understand the assignment of character literals:

```
char characterA=65; // an integer literal representation of character A
char characterB=0102; // an octal literal representation of character B
char characterC=0x43; // a hexadecimal representation of character C
```

In the preceding code snippet, different values of integer literals are assigned to character literals and all are legal as they are written in unsigned 16-bit range. However, if you assign an integer literal which is out of unsigned 16-bit range, then the compiler generates error, provided that you have not explicitly typecast its value. Consider the following code snippet:

```
char illegalchar=67875;
```

During compilation, the preceding code snippet generates an error. If you assign an integer literal for a character, which is not in the unsigned 16-bit range, then the compiler must be notified explicitly by typecasting. For example, the following code snippet explicitly typecasts the integer literal to char:

```
char legalchar=(char)67875;
```

Here, the integer literal 67875 is out of the unsigned 16-bit range, so it is typecast by adding char before it. This typecast intimates the compiler that the programmer is aware of the possible loss of precision due to which compiler does not generate any error.

Apart from all the primitive literals discussed so far in this chapter, sometimes you may also come across String literals. Although String is not a primitive datatype in Java, String values can be represented as literals. Let's now discuss String literals in detail in the next subsection.