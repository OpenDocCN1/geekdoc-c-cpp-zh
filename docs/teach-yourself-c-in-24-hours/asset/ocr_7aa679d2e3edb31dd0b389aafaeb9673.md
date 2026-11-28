The assignment statement could be written in the following two ways and still work the same way:

```
x=a+b;
```

```
x = a + b ;
```

The compiler ignores whitespace (or the lack of it). Whitespace cannot be used inside a variable name, so the variable pLayerScore could not be referred to as pLayer Score.

The tabs or spaces that serve the purpose of indentation in programs is whitespace. Proper indentation makes it easier to see when a program block or function block begins and ends.

# Compound Statements

Several statements can be grouped together as a compound statement, which begins with an opening brace { and ends with a closing brace }. A compound statement can appear anywhere a single statement could.

Although every statement in a compound statement must end with a semicolon, the compound statement itself does not end with a semicolon. Here's an example:

```
{
 temp = a;
 a = b;
 b = temp;
}
```

This compound statement swaps the values in the variables a and b using a variable named temp as a temporary holding place for one value.

# Expressions

An expression is any part of a statement that returns a value, as in this simple example:

```
x = y + 13;
```

This statement makes the variable x equal to the variable y plus 13. So, if y equals 20, x equals 33. The entire statement also returns the final value of x, so it's also an expression. To understand this better, consider a more complex statement:

```
z = x = y + 13;
```

This statement consists of three expressions:

+   The expression y + 13 is stored in the variable x.