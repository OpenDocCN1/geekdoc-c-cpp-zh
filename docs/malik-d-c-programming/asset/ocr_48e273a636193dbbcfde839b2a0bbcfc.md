The statement:

```
```
string name = "William Jacob";
```
```

declares name to be a string variable and initializes name to "William Jacob". The position of the first character, W, in name is 0; the position of the second character, i, is 1; and so on. That is, the position of the first character in a string variable starts with 0, not 1.

The variable name can store (just about) any size string.

Chapter 3 discussed I/O operations on the string type; Chapter 4 explained relational operations on the string type. We recommend that you revise Chapters 3 and 4 and review the I/O and relational operations on the string type.

Other operators, such as the binary operator + (to allow the string concatenation operation) and the array index (subscript) operator [ ], have also been defined for the data type string. Let's see how these operators work on the string data type.

Suppose you have the following declarations:

```
```
string str1, str2, str3;
```
```

The statement:

```
```
str1 = "Hello There";
```
```

stores the string "Hello There" in str1. The statement:

```
```
str2 = str1;
```
```

copies the value of str1 into str2.

If str1 = "Sunny", the statement:

```
```
str2 = str1 + " Day";
```
```

stores the string "Sunny Day" into str2.

Suppose str1 = "Hello" and str2 = "There". The statement:

```
```
str3 = str1 + " " + str2;
```
```

stores "Hello There" into str3. This statement is equivalent to the statement:

```
```
str3 = str1 + ' ' + str2;
```
```

Also, the statement:

```
```
str1 = str1 + " Mickey";
```
```

updates the value of str1 by appending the string " Mickey" to its old value. Therefore, the new value of str1 is "Hello Mickey".