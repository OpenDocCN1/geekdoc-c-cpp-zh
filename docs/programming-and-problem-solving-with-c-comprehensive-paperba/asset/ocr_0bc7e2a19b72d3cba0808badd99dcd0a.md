# Precedence of Operators

In Chapter 3, we discussed the rules of precedence—the rules that govern the evaluation of complex arithmetic expressions. C++'s rules of precedence also govern relational and logical operators. Here's a list showing the order of precedence for the arithmetic, relational, and logical operators (with the assignment operator thrown in as well):

+   ! Unary - Unary - Highest precedence
+   * / %
+   + -
+   < <= > >=
+   == !=
+   &&
+   ||
+   = Lowest precedence

Operators on the same line in the list have the same precedence. If an expression contains several operators with the same precedence, most of the operators group (or _associate_) from left to right. For example, the expression

```
a / b * c
```

means (a / b) * c, not a / (b * c). However, the unary operators (!, unary *, unary -) group from right to left. Although you'd never have occasion to use this expression,

```
!!badData
```

its meaning is !(!badData) rather than the meaningless (!!)badData. Appendix B, "Precedence of Operators," lists the order of precedence for all operators in C++. In skimming the appendix, you can see that a few of the operators associate from right to left (for the same reason we just described for the ! operator).

Parentheses are used to override the order of evaluation in an expression. If you're not sure whether parentheses are necessary, use them anyway. The compiler disregards unnecessary parentheses. So, if they clarify an expression, use them. Some programmers like to include extra parentheses when assigning a relational expression to a Boolean variable:

```
dataInvalid = (inputVal == 0);
```

The parentheses are not actually needed here; the assignment operator has the lowest precedence of all the operators we've just listed. So we could write the statement as

```
dataInvalid = inputVal == 0;
```

Some people find the parenthesized version more readable, however.

One final comment about parentheses: C++, like other programming languages, requires that parentheses always be used in pairs. Whenever you write a complicated expression, take a minute to go through and pair up all of the opening parentheses with their closing counterparts.