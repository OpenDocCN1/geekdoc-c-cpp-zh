```
case ExpressionType.Constant:
ConstantExpression constExpr = (ConstantExpression)expression;
Console.WriteLine("(0) Const Value: {1}", output, constExpr.Value);
break;
case ExpressionType.Parameter:
ParameterExpression paramExpr = (ParameterExpression)expression;
Console.WriteLine("(0) Param Type: {1}", output,
paramExpr.ParameterType.Name);
break;
case ExpressionType.Equal:
case ExpressionType.AndAlso:
case ExpressionType.GreaterThan:
BinaryExpression binExpr = (BinaryExpression)expression;
if (binExpr.Method != null)
{
Console.WriteLine("(0) Method: {1}", output,
binExpr.Method.Name);
}
else
{
Console.WriteLine(output);
}
DisplayTree(indent, "*Left", binExpr.Left);
DisplayTree(indent, "*Right", binExpr.Right);
break;
case ExpressionType.MemberAccess:
MemberExpression memberExpr = (MemberExpression)expression;
Console.WriteLine("(0) Member Name: {1}, Type: {2}", output,
memberExpr.Member.Name, memberExpr.Member.Type.Name);
DisplayTree(indent, "*Member Expr", memberExpr.Expression);
break;
default:
Console.WriteLine();
Console.WriteLine("(0) {1}", expression.NodeType,
expression.Type.Name);
break;
}
```

The expression that is used for showing the tree is already well known. It's a lambda expression with a Racer parameter, and the body of the expression takes racers from Brazil only if they have won more than six races:

```
Expression<Func<Racer, bool>> expression =
r => r.Country == "Brazil" && r.Wins > 6;

DisplayTree(0, "Lambda", expression);
```

Looking at the tree result, you can see from the output that the lambda expression consists of a Parameter and an AndAlso node type. The AndAlso node type has an Equal node type to the left and a GreaterThan node type to the right. The Equal node type to the left of the AndAlso node type has a MemberAccess node type to the left and a Constant node type to the right, and so on:

```
Lambda NodeType: Lambda, Expr: r => (r.Country == "Brazil")
    AndAlso r.(Wins > 6)
        Parameter NodeType: Parameter, Expr: r Param Type: Racer
        Body NodeType: AndAlso, Expr: (r.Country == "Brazil")
            AndAlso r.(Wins > 6)
        >> Left: NodeType: Equal, Expr: (r.Country == "Brazil") Method: op_Equality
```