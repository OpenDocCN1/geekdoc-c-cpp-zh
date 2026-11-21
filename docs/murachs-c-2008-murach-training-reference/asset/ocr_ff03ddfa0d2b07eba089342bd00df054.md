# How to use the logical operators

Figure 5-2 shows how to use the logical operators to code a compound Boolean expression that consists of two or more Boolean expressions. For example, the first compound expression in this figure uses the && operator. As a result, it evaluates to true if both the expression before the && operator and the expression after the && operator evaluate to true. Conversely, the second compound expression uses the || operator. As a result, it evaluates to true if either the expression before the || operator or the expression after the || operator evaluates to true.

When you use the && and || operators, the second expression is only evaluated if necessary. To illustrate, suppose that the value of subtotal in the first example is less than 250. Then, the first expression evaluates to false. That means that the entire expression evaluates to false regardless of the value of the second expression. As a result, the second expression isn’t evaluated.

You can also use two or more logical operators in the same expression, as illustrated by the third and fourth examples. When you do, you should know that And operations are performed before Or operations. In addition, both arithmetic and relational operations are performed before logical operations. If you need to change this sequence or if there’s any doubt about how an expression will be evaluated, you can use parentheses to control or clarify the sequence.

If necessary, you can use the Not operator (!) to reverse the value of an expression as illustrated by the last example in this figure. Because this can create code that’s difficult to read, however, you should avoid using this operator whenever possible. For example, instead of coding

```
! (subtotal < 100)
```

you can code

```
subtotal >= 100
```

Although both expressions return the same result, the second expression is easier to read.