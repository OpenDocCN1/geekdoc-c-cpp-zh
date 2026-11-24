Casting can be used to round-off a given value. Consider the following statement:

```
X= (int) (y+0.5);
```

If y is 37.7, y+0.5 is 38.2 and on casting, the result becomes 38, the value that is assigned to X. Of course, the expression, being cast is not changed. When combining two different types of variables in an expression, never assume the rules of automatic conversion. It is always a good practice to explicitly force the conversion. It is more safer and more portable. For example, when y and p are double and m is int, the following two statements are equivalent.

```
y = p + m;
y = p + (double)m;
```

However, the second statement is preferable. It will work the same way on all machines and is more readable.

6.Casting can be used to round-off a given value. (True/False)

7.The value of A in the expression A=(int)11.35/(int)14.5 is ________. 8.If the value of X is 35.2, then the value of A in the expression: A = (int)(X+0.5); is ________.

# 3.4 The type char

A single character can be defined as a character( char) type data. Characters are usually stored in 8 bits (one byte) of internal storage. The qualifier signed or unsigned may be explicitly applied to char. While unsigned chars have values between 0 and 255, signed chars have values from - 128 to 127.

A character constant is formed by enclosing the character within a pair of single quote marks. So 'b', '.' and '5' are all valid examples of character constants. Note that a character constant, which is a single character enclosed in single quotes is different from a character string, which is any number of characters enclosed in double quotes.