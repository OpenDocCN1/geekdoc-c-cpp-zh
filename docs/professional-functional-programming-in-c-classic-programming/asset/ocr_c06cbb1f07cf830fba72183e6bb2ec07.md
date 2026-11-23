```
ConstantExpression constantExpression) {
    return constantExpression.Value.ToString();
}

static string ConvertUnknownMethodCallExpressionToTsql(
    string methodName,
    ReadOnlyCollection<Expression> methodArguments) {
    // try to build a somewhat helpful string for
    // method calls that aren't supported
    StringBuilder builder = new StringBuilder();
    builder.AppendFormat("UnsupportedMethod({0}", methodName);
    bool firstArg = true;
    foreach (var argument in methodArguments) {
        if (firstArg) {
            builder.Append(", ");
        }
        else {
            firstArg = false;
            builder.Append(ConvertExpressionToTsql(argument));
        }
    }
    builder.Append(")");
    return builder.ToString();
}
```

Looking at this code, you might notice the similarities to the implementation of the ExpressionDumper. Both are, in fact, algorithms that translate a given expression into some other format — a readable output format in the case of the ExpressionDumper, a SQL format in the case of this example.

# GENERATING EXPRESSIONS

Making the step from analyzing expressions to constructing them isn't difficult. With the help of the ExpressionDumper and the support of the C# compiler (as far as it currently goes), it's easy to find out how common expressions are represented in the trees. The Expression class has a lot of helper functions that make it easy to construct new expression trees at runtime. These can then be used in any APIs that use function passing (by compiling the expression trees) or in those that use the expression trees directly (like LINQ). This can be a modern form of dynamic querying, using expression trees as an intermediate step and thereby increasing flexibility, security, and type safety.

Here's the expression tree again for the add function:

```
LambdaExpression (
    Parameters:
        ParameterExpression (x)
        ParameterExpression (y)
    Body:
        BinaryExpression:Add (
            Left:
```