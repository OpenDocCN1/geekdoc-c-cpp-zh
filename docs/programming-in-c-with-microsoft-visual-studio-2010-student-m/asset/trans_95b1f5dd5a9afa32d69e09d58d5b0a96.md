

## 表达式类型

| 类 | 说明 |
|---|---|
| Expression 类 | 提供用于创建其他表达式对象的静态方法 |
| BinaryExpression 类 | 表示带有二元运算符的表达式 |
| ConstantExpression 类 | 表示表达式中的常量引用 |
| MemberExpression 类 | 表示对成员的引用，例如类型中的属性 |
| UnaryExpression 类 | 表示表达式中的一元运算 |
| Expression<TDelegate> 类 | 表示 Lambda 表达式 |

## 关键点

表达式树中的每个节点都是一个表达式对象。.NET Framework 类库中的 System.Linq.Expressions 命名空间定义了表达式类型，你可以使用这些类型来表示任何有效的 C# 表达式。所有这些类型都继承自 System.Linq.Expressions 命名空间中的 Expression 类。

> 注意：如果你开发 Windows® Presentation Foundation (WPF) 应用程序，应当注意 WPF 定义了一个 Expression 类型。你需要使用 System.Linq.Expressions 命名空间中的 Expression 类型，因此为该命名空间创建别名并使用别名可以避免歧义。

以下代码示例演示如何为名为 Expressions 的 System.Linq.Expressions 命名空间添加别名。

```
using Expressions = System.Linq.Expressions;
```

## 使用 Expression 类组合表达式

你可以使用相应的表达式类型来构建简单表达式。然后，可以使用 Expression 类将这些简单表达式组合成更复杂的表达式。Expression 类是一种抽象类型，充当各种表达式类型的父类。Expression 类还提供大量静态工厂方法，可使用 C# 语言中提供的任何运算符将表达式组合到新的表达式树中。例如，Expression.Add 工厂方法接受两个 Expression 对象，并生成一个新的表达式树，该树使用加法运算符 (+) 将它们组合在一起。

> 注意：以下部分介绍一些常用的表达式类型以及用于构造它们的静态工厂方法。System.Linq.Expressions 命名空间中还有许多其他表达式类型可用。

## BinaryExpression 类

BinaryExpression 类表示使用二元运算符（例如 +、-、> 或 <）来组合子表达式的表达式。Expression.Add、Expression.Subtract、Expression.GreaterThan 和 Expression.LessThan 等方法返回 BinaryExpression 对象。以下代码示例演示如何创建用于添加两个值的 BinaryExpression 对象。

```
// Assume that expression1 and expression2 are expression tree objects.
BinaryExpression myExp = Expression.Add(expression1, expression2);
```

## ConstantExpression 类

你可以使用 ConstantExpression 类来表示常量值。要创建 ConstantExpression 对象，请使用 Expression.Constant 静态方法。必须将值（以及可选的作为 System.Type 对象的类型）作为参数提供给 Constant 方法。请注意，可以使用 typeof 运算符来返回类型的类型。

以下代码示例演示如何为整数值 5 定义 ConstantExpression 表达式。

```
ConstantExpression constant = Expression.Constant(5, typeof(int));
```

## MemberExpression 类

MemberExpression 类使你能够引用对象的属性或字段。例如，可以使用 MemberExpression 对象来表示二元表达式 x.member > 20 中的 x.member 表达式。

要创建 MemberExpression 类的实例，请使用 Expression 类的静态 MakeMemberAccess 方法。MakeMemberAccess 方法接受两个参数：一个是以 Expression 对象形式引用包含该成员的对象，另一个是以 System.Reflection.MemberInfo 对象形式引用成员本身。表示该对象的 Expression 对象可以是传递给 Lambda 表达式的参数的引用（此内容将在本主题后面介绍），也可以是 Constant 表达式（如果需要引用在 Lambda 表达式外部创建的对象）。

> 注意：可以使用反射来创建表示对象成员的 MemberInfo 对象。使用反射获取成员引用的内容将在下一主题中介绍。

以下代码示例演示如何创建 MemberExpression 对象以访问名为 myData 的 MyType 类型对象的属性。

```
// Assume that the propertyInfo object is a valid instance of the
// MemberInfo class that references a field that the MyType type
// exposes.

MyType myData = ...;

MemberExpression member = Expression.MakeMemberAccess(
    Expression.Constant(myData), propertyInfo);
```

偶尔，你可能需要访问类型的静态成员。在这种情况下，可以将 null 指定为 MakeMemberAccess 方法的第一个参数，而不是引用对象的特定实例。以下代码示例演示如何创建 MemberExpression 对象以访问静态属性。

```
// Assume that the propertyInfo object is a valid instance of the
// MemberInfo object that references a static property of a type.
MemberExpression staticProperty =
    Expression.MakeMemberAccess(null, propertyInfo);
```

## UnaryExpression 类

UnaryExpression 类表示基于一元运算的表达式，即仅作用于单个参数的运算。一元运算的示例是对值取负。要创建对值取负的一元表达式，请使用 Expression 类的静态 Negate 方法，如以下代码示例所示。

```
// Assume that the parameter is a valid ParameterExpression object.
Expressions.UnaryExpression negation =
Expressions.Expression.Negate(parameter);
```

还可以使用以下方法来创建 UnaryExpression 对象：

- ArrayLength。此方法创建一个表达式，用于返回作为参数提供的一维数组的长度。
- Convert。此方法创建一个表达式，用于将第一个参数指定的对象转换为由第二个参数（System.Type 对象）指定的类型。
- ConvertChecked。此方法创建一个表达式，用于将第一个参数指定的对象转换为由第二个参数（System.Type 对象）指定的类型，并对转换执行溢出检查。
- Negate。此方法创建一个表达式，用于对表达式的值取负。
- NegateChecked。此方法创建一个表达式，用于对表达式的值取负并检查数值溢出。
- Not。此方法创建一个表达式，用于对参数执行按位 NOT 运算。
- Quote。此方法创建一个表达式，用于返回参数类型的常量值。
- TypeAs。此方法创建一个表达式，用于执行显式引用或装箱转换，如果转换失败则返回 null。
- UnaryPlus。此方法创建一个表达式，用于执行一元加运算。

## 生成 Lambda 表达式

Lambda 表达式包含两个主要元素：参数列表和主体。主体可以基于涉及这些参数的计算返回一个值。例如，以下代码示例显示了一个采用名为 x 的单个参数的 Lambda 表达式。Lambda 表达式的主体是基于此参数的二元表达式。

```
x => x > 2
```

你可以使用泛型 Expression<TDelegate> 类型来构建表示 Lambda 表达式的表达式树。TDelegate 类型参数应引用与 Lambda 表达式签名匹配的委托。在此示例中，可以使用 Func<int, int, bool>，它表示采用单个整数参数并返回布尔值的委托。

你可以使用 Expression.Parameter 方法来构建表示 Lambda 表达式参数的表达式树。此方法需要参数类型和名称作为参数。然后，可以构建引用此参数并执行指定计算的 BinaryExpression 对象。最后，可以使用泛型 Expression.Lambda 方法将这两个表达式树组合成 Lambda 表达式，并将 Lambda 表达式引用的委托类型指定为类型参数。以下代码示例演示如何为前面代码示例中的 Lambda 表达式生成表达式树。

```
Expression<Func<int, bool>> lambda = null;
ParameterExpression pe = Expression.Parameter(typeof(int), "x");
ConstantExpression two = Expression.Constant(2, typeof(int));
BinaryExpression body = Expression.GreaterThan(pe, two);
lambda = Expression.Lambda<Func<int, bool>>(body, pe);
Console.WriteLine(lambda.ToString());
```

以下代码示例显示此代码生成的输出。

```
x => (x > 2)
```

问题：如何定义一个表达式来检查名为 x 的成员是否等于常量值 24？

