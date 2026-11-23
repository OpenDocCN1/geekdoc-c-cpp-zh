NOTE You can read more about cancellation and the CancellationToken in Chapter 21.

# # EXPRESSION TREES

With LINQ to Objects, the extension methods require a delegate type as parameter; this way, a lambda expression can be assigned to the parameter. Lambda expressions can also be assigned to parameters of type Expression<T>. The C# compiler defines different behavior for lambda expressions depending on the type. If the type is Expression<T>, the compiler creates an expression tree from the lambda expression and stores it in the assembly. The expression tree can be analyzed during runtime and optimized for querying against the data source.

Let's turn to a query expression that was used previously:

```
```csharp
var brazilRacers = from r in racers
           where r.Country == "Brazil"
           orderby r.Wins
           select r;
```
```

The preceding query expression uses the extension methods Where, OrderBy, and Select. The Enumerable class defines the Where extension method with the delegate type Func<T, bool> as parameter predicate:

```
```csharp
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source, Func<TSource, bool> predicate);
```
```

This way, the lambda expression is assigned to the predicate. Here, the lambda expression is like an anonymous method, as explained earlier:

```
```csharp
Func<Racer, bool> predicate = r => r.Country == "Brazil";
```
```

The Enumerable class is not the only class for defining the Where extension method. The Where extension method is also defined by the class Queryable<T>. This class has a different definition of the Where extension method:

```
```csharp
public static IQueryable<TSource> Where<TSource>(
    this IQueryable<TSource> source,
    Expression<Func<TSource, bool>> predicate);
```
```

Here, the lambda expression is assigned to the type Expression<T>, which behaves differently:

```
```csharp
Expression<Func<Racer, bool>> predicate = r => r.Country == "Brazil";
```
```

Instead of using delegates, the compiler emits an expression tree to the assembly. The expression tree can be read during runtime. Expression trees are built from classes derived from the abstract base class Expression. The Expression class is not the same as Expression<T>. Some of the expression classes that inherit from Expression include BinaryExpression, ConstantExpression, InvocationExpression, LambdaExpression, NewExpression, NewArrayExpression, TernaryExpression, UnaryExpression, and more. The compiler creates an expression tree resulting from the lambda expression.

For example, the lambda expression r.Country == "Brazil" makes use of ParameterExpression, MemberExpression, ConstantExpression, and MethodCallExpression to create a tree and store the tree in the assembly. This tree is then used during runtime to create an optimized query to the underlying data source.

With the sample application, the method DisplayTree is implemented to display an expression tree graphically on the console. In the following example, an Expression object can be passed, and depending on the