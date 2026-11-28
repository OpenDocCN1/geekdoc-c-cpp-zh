Two of the relational operators actually test for a pair of relationships. The >= operator determines whether the operand on its left is greater than or equal to the operand on the right. If a is 4, b is 6, and c is 4, both of the following expressions are true:

```
b >=
a >=
c
```

and the following expression is false:

```
a >= 5
```

The <= operator determines whether the operand on its left is less than or equal to the operand on its right. Once again, if a is 4, b is 6, and c is 4, both of the following expressions are true:

```
a <= c
b <= 10
```

and the following expression is false:

```
b <= a
```

The last relational operator is !=, which is the not-equal operator. It determines whether the operand on its left is different than (i.e., not equal to) the operand on its right, which is the opposite of the == operator. As before, if a is 4, b is 6, and c is 4, both of the following expressions are true:

```
a != b
b != c
```

These expressions are true because a is not equal to b and b is not equal to c. However, the following expression is false because a is equal to c:

```
a != c
```

Table 4-2 shows other relational expressions and their true or false values.

**Table 4-2 Example Relational Expressions (Assume x is 10 and y is 7.)**

| Expression | Value |
| :--- | :--- |
| x < y | false, because x is not less than y. |
| x > y | true, because x is greater than y. |
| x >= y | true, because x is greater than or equal to y. |
| x <= y | false, because x is not less than or equal to y. |
| y != x | true, because y is not equal to x. |

# What Is Truth?

If a relational expression can evaluate to either true or false, how are those values represented internally in a program? How does a computer store true in memory? How does it store false?

As you saw in Program 2-16, those two abstract states are converted to numbers. This can be confusing, especially for new programmers, because in C++ zero is considered false, and any nonzero value is considered true. The C++ keyword false is stored as 0, and the keyword true is stored as 1. And when a relational expression is false it evaluates to 0. However, when a relational expression is true it does not always evaluate to 1. Though it usually does, it can actually evaluate to any nonzero value.