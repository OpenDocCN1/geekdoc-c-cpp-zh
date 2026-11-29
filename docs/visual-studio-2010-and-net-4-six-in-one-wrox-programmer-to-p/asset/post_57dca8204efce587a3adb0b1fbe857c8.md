
## Lambda Expressions

Lambda expressions provide a new and concise syntax to describe an anonymous function that can contain expressions and statements, and can be used to create delegates or expression tree types. Lambda expressions use the lambda operator =>, which is read as “goes to.” The left side of the lambda operator specifies the input parameters (if any), and the right side holds the expression or statement block. The lambda expression x => x * x is read “x goes to x times x.”

With C# 2.0, you could create anonymous methods to avoid the need for a separate method declaration. In C# 1.0, you should have used explicit delegates like this:

```csharp
class Program
{
    delegate double BinaryOperation(double op1, double op2);

    static void Main(string[] args)
    {
        double op1 = 12.3;
        double op2 = 23.4;
        BinaryOperation operation = MyOperation;
        double result = operation(op1, op2);
    }

    static double MyOperation(double op1, double op2)
    {
        return (op1 + op2) / op2;
    }
}
```

With C# 2.0 anonymous methods, this gets easier because there is no need for writing the MyOperation method explicitly:

```csharp
static void Main(string[] args)
{
    double op1 = 12.3;
    double op2 = 23.4;
    BinaryOperation operation = delegate(double x, double y) { return (x + y) / y; };
    double result = operation(op1, op2);
}
```

Lambda expressions provide more concise syntax and type inference so that the operation delegate can even be described in a more straightforward way:

```csharp
static void Main(string[] args)
{
    double op1 = 12.3;
    double op2 = 23.4;
    BinaryOperation operation = (x, y) => (x + y) / y;
    double result = operation(op1, op2);
}
```

Lambda expressions can contain statements as well and can refer to outer variables, just like in the following example:

```csharp
double op1 = 12.3;
double op2 = 23.4;
double factor = 45.6;
BinaryOperation operation = (x, y) =>
{
    Console.WriteLine(factor);
    return factor * (x + y) / y;
};
double result = operation(op1, op2);
```

## Query Expressions

Query expressions provide the “language-integrated” experience of LINQ, because they provide syntax similar to SQL to describe a query. A query expression begins with a from clause and ends with a select or group clause. Other valid clauses for the middle of the expression include from, let, where, join, and orderby.

Let's take a look at an example:

```csharp
string[] fruits = { "Apple", "Peach", "Orange", "Banana", "Lemon", "Pear",
    "Grapefruit", "Watermelon", "Plum" };
var filteredFruits =
    from fruit in fruits
    where fruit.StartsWith("P") && fruit.Length < 20
    orderby fruit
    select fruit;
```

The strength of this notation is that it describes the intention of what you would like to get as a result, instead of defining how you want to obtain that.

The C# compiler translates a query expression into method invocations. For example, the where clause will translate into a call to a Where method, the orderby clause will translate into a call to an OrderBy method, and so on. These methods must be extension methods or instance methods on the type being queried. So, in the preceding example, the type representing fruits must have this characteristic. The method (not the compiler) will determine how to execute the query at run-time. The compiler would transform the previous query expression into the following:

```csharp
var filteredFruits =
    fruits.Where(f => f.StartsWith("P") && f.Length < 20)
    .OrderBy(f => f)
    .Select(f => f);
```

The lambda expressions in this query are simple, like f => f in the arguments of OrderBy and Select methods.

Behind the scenes, the C# compiler is performing a translation of the query expression and looking for matching methods to invoke. This means that the compiler will use the IEnumerable<T> or IQueryable<T> extension methods, when available. When importing the System.Linq namespace with a using clause, the compiler would find appropriate extension methods for Select and OrderBy. You could also leave out the System.Linq namespace and write your own extension methods to replace the standard LINQ implementations completely.

This kind of extensibility of query expressions makes LINQ a very powerful feature that enables the shift from an imperative data-processing model to the declarative one.

## Expression Trees

LINQ expressions can run against objects sitting in the memory, as well as against external objects (for example, entities represented by a SQL Server database). Consider the following simple LINQ query:

```csharp
var q = from o in orders, c in customers
where o.ShipCity == "London" && o.CustomerID == c.CustomerID
select new { o.OrderDate, c.CompanyName, c.ContactTitle, c.ContactName };
```

When the customers collection in this query represents a simple memory object, the query runs against this object. However, when customers collection represents a LINQ provider (that is, it implements the IQueryable<T>, where T is the type of the data in customers), something very different happens.

Instead of compiling instructions in the sample query to execute, the compiler creates code to prepare an expression tree representing the query. The code that is compiled is passing this expression tree to the LINQ provider implemented by the customers object (through the IQueryable<T> interface). The provider can analyze this expression tree, and execute the query accordingly.

For example, if customers represents a Table<Customer> object that implements the IQueryable<Customer> interface, the related LINQ provider creates a SQL query string and runs it on the appropriate SQL Server database. For the preceding query, the SQL query string generated by the provider looks something like this:

```sql
exec sp_executesql N'SELECT [t1].[CompanyName], [t1].[ContactName],
[t1].[ContactTitle], [t0].[OrderDate]
FROM [Orders] AS [t0], [Customers] AS [t1]
WHERE ([t0].[ShipCity] = @p0) AND ([t0].[CustomerID] = [t1].[CustomerID])',
N'@p0 nvarchar(6)', @p0 = N'London'
```

By using the Expression<T> class, you can direct the compiler to create an expression tree from a lambda expression. Consider the following example:

```csharp
Expression<Func<int, int>> expression = x => x + 12;
```

The expression variable is a tree that can be manipulated, or, after the manipulation, it can be compiled and evaluated:

```csharp
var value = expression.Compile().Invoke(42);
```

This discussion does not dive any deeper into this topic because several books dealing with LINQ explain it in more depth.

## Automatic Properties

Automatic properties are shortcuts to define properties that use simple backing fields with the trivial get and set accessors. For example, the following backing field and property declaration can be changed to automatic properties:

```csharp
// --- Backing field
private string _Name;

// --- Property using the backing field
public string Name
{
    get { return _Name; }
    set { _Name = value; }
}
```

With automatic properties, that same snippet can be written much more briefly as follows:

```csharp
public string Name { get; set; }
```

You must provide both the get and set accessors in the definition. If you want to narrow the scope (for example, if you intend to declare a read-only property), then you must use access modifiers. For example, the following property declaration allows read-only access from external entities:

```csharp
public string Name { get; private set; }
```

Behind the scenes, automatic properties use backing fields, but per the C# language specification, these cannot be accessed from the code directly.

## Object Initializers

Types within the .NET Framework rely heavily on the use of properties. When instantiating and using new classes, it is very common to write code like this:

```csharp
public class Customer
{
    int ID { get; set; }
    string Name { get; set; }
    bool IsKeyAccount { get; set; }
}

// ...
Customer customer = new Customer();
customer.ID = 112;
customer.Name = "John Doe";
customer.IsKeyAccount = true;
```

Object initializers allow you to rewrite the preceding code with exactly the same semantics but with a shorter and more expressive syntax:

```csharp
customer = new Customer { ID=112, Name="John Doe", IsKeyAccount=true };
```
