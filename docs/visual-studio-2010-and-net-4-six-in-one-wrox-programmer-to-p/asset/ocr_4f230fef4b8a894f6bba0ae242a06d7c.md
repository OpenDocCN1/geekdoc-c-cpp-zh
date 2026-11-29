when customer is Nothing, because all the three expressions are evaluated and put to the evaluation stack before calling the If function.

```
If(customer Is Nothing, customer.Name, "<unknown>")
```

A conditional If expression tests an expression and returns a value. Unlike the If run-time function, however, a conditional expression only evaluates its operands if necessary. Using If in the code above instead If no exception occurs.

The operator has two forms:

+   If(CondExpr, Expr1, Expr2) — Evaluates CondExpr, and, when it’s true, evaluates Expr1 as the operation result; otherwise evaluates Expr2.

+   If(Expr, NullExpr) — Evaluated as if it were If(Expr IsNot Nothing, Expr, NullExpr).

# SUMMARY

Currently an object-oriented language with functional programming features, Visual Basic began its life in the 1990s as a general-purpose, high-level language with very simple constructs. The ancestor of Visual Basic was BASIC developed by John G. Kemeny and Thomas E. Kurtz in 1964; today, you can still recognize the roots of that unstructured language.

At the end of the twentieth century, Visual Basic 6.0 became a very popular programming language with a large camp of developers using it. .NET turned Visual Basic into a real object-oriented language, and launched debates within the community as to whether it is still the same language or a new one.

Visual Basic evolved in parallel with the .NET Framework. New features and changes in the CLR and in the framework’s class libraries inspired the language to embed new paradigms beside the object-oriented programming (OOP) principles.

In Chapter 22, you will learn the new features of Visual Basic 2010, including auto-implemented properties, multi-line lambda expressions, dynamic support, covariance, and contravariance.