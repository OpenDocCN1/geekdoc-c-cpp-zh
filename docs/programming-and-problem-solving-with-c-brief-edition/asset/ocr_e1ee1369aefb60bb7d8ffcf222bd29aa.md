# # Relational Operators

Another way of assigning a value to a Boolean variable is to set it equal to the result of comparing two expressions with a relational operator. Relational operators test a relationship between two values.

Let's look at an example. In the following program fragment, lessThan is a Boolean variable and i and j are int variables:

```
cin >> i >> j;
lessThan = (i < j); // Compare i and j with the "less than"
// relational operator, and assign the
// resulting Boolean value to lessThan
```

By comparing two values, we assert that a relationship (such as "less than") exists between them. If the relationship does exist, the assertion is true; if not, it is false. We can test for the following relationships in C++:

| Operator | Relationship Tested |
| :--- | :--- |
| == | Equal to |
| != | Not equal to |
| > | Greater than |
| < | Less than |
| >= | Greater than or equal to |
| <= | Less than or equal to |

An expression followed by a relational operator followed by an expression is called a relational expression. The result of a relational expression is of type bool. For example, if x is 5 and y is 10, the following expressions all have the value true:

+   - x == y
+   - x > y
+   - x < y
+   - x >= y
+   - x <= y

If x is the character 'M' and y is 'R', the values of the expressions are still true because the relational operator <, used with letters, means "comes before in the alphabet," or, more properly, "comes before in the collating sequence of the character set." For example, in the widely used ASCII character set, all of the uppercase letters are in alphabetical order, as are the lowercase letters, but all of the uppercase letters come before the lowercase letters. So

```
'M' < 'R'
```

and

```
'm' < 'r'
```

have the value true, but

```
'm' < 'R'
```

has the value false.