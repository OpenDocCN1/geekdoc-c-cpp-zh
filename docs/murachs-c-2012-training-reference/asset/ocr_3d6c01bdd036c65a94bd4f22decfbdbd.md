# The syntax of the if-else statement

```
if (booleanExpression) { statements }
[else if (booleanExpression) { statements }] ...
[else { statements }]
```

# If statements without else if or else clauses

# With a single statement

```
if (subtotal >= 100)
    discountPercent = .2m;
```

# With a block of statements

```
if (subtotal >= 100)
{
    discountPercent = .2m;
    status = "Bulk rate";
}
```

# An if statement with an else clause

```
if (subtotal >= 100)
    discountPercent = .2m;
else
    discountPercent = .1m;
```

# An statement with else if and else clauses

```
if (subtotal >= 100 && subtotal < 200)
    discountPercent = .2m;
else if (subtotal >= 200 && subtotal < 300)
    discountPercent = .3m;
else if (subtotal >= 300)
    discountPercent = .4m;
else
    discountPercent = .1m;
```

# Nested if statements

```
if (customerType == "R")
{
    if (subtotal >= 100)
        discountPercent = .2m;    // begin nested if
    else
        discountPercent = .1m;    // end nested if
}
else    // customerType isn't "R"
{
    discountPercent = .4m;
}
```

# Description

+   - An if-else statement, or just if statement, always contains an if clause. In addition, it can contain one or more else if clauses and a final else clause.
+   - If a clause requires just one statement, you don't have to enclose the statement in braces. You can just end the clause with a semicolon.
+   - If a clause requires more than one statement, you enclose the block of statements in braces.

Figure 5-3 How to code if-else statements