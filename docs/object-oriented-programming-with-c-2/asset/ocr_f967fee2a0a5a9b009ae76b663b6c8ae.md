with each block of statements is a condition and all conditions being mutually exclusive, we tend to use else-if ladder. Since the conditions are mutually exclusive, only one condition would evaluate to true at any point of time resulting in the selection of the corresponding block of statements. Even though programming situation is implementable using else-if ladder, the code becomes more complex when the no. of conditions increase since the degree of readability decreases. Fortunately C++ provides switch structure, an alternative to else-if ladder, which simplifies the code and enhances readability when we need to implement problems which involve selection of one out of many alternatives.

# Syntax of switch structure is:

```
switch (expression)
{
    case v1:
        statements-1;
        break;
    case v2:
        statements-2;
        break;
    .
    .
    .
    case vn:
        statements-3;
        break;
    default:
        statements;
        break;
}
```

Here, expression is an integer or char expression. It evaluates to either an integer or a character. v1, v2, ..., vn are the case labels. The expression of the switch statement can take any of the case labels. If it takes v1, statements-1 will get executed and the break statement following it causes the skipping of the switch structure. The control goes to the statement following the closing brace of the switch structure. If the expression takes v2, the corresponding block of statements-2 will get executed and the switch statement is exited and so on. The block of statements to be executed depends on the value taken by the expression. If none of the values is taken by the expression, the statements following the default option will get executed. Thus, the switch statement acts as selector of one block out of many blocks of statements.

# Points to remember:

+   - The case labels should not be float values or boolean expressions.
+   - The case labels v1, v2, ..., vn should be distinct.
+   - The order of their presence is immaterial.
+   - After each case, there should be a break statement.
+   - Default case is optional.

| Program 5.11 To Accept a Digit and Display it in Word |
| :-: |
| #include <iostream.h> |
| | 
| int main(void) |
| { |