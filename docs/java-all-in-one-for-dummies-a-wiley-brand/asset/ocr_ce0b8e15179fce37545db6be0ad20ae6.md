# Using the Conditional Operator

Java has a special operator called the conditional operator that's designed to eliminate the need for if statements in certain situations. It's a ternary operator, which means that it works with three operands. The general form for using the conditional operator is:

```
boolean-expression ? expression-1 : expression-2
```

The boolean expression is evaluated first. If it evaluates to true, expression-1 is evaluated, and the result of this expression becomes the result of the whole expression. If the expression is false, expression-2 is evaluated, and its results are used instead.

Suppose that you want to assign a value of 0 to an integer variable named salesTier if total sales are less than $10,000 and a value of 1 if the sales are $10,000 or more. You could do that with this statement:

```
int tier = salesTotal > 10000.0 ? 1 : 0;
```

Although not required, a set of parentheses helps make this statement easier to follow:

```
int tier = (salesTotal > 10000.0) ? 1 : 0;
```

One common use for the conditional operator is when you're using concatenation to build a text string, and you have a word that may need to be plural based on the value of an integer variable. Suppose that you want to create a string that says "You have x apples", with the value of a variable named appleCount substituted for x. But if apples is 1, the string should be "You have 1 apple", not "You have 1 apples".

The following statement does the trick:

```
String msg = "You have " + appleCount + " apple" + ((appleCount>1) ? "s" : ".");
```

When Java encounters the ? operator, it evaluates the expression (appleCount>1). If true, it uses the first string (s.). If false, it uses the second string (".).

# Comparing Strings

Comparing Strings in Java takes a little extra care, because the == operator really doesn't work the way it should. Suppose that you want to know whether a string variable named answer contains the value "Yes". You may be tempted to code an if statement like this: