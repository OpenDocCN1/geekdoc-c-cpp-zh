```
var query = from r in Formula1.GetChampions()
 where r.Country == "Brazil"
 orderby r.Wins descending
 select r;

foreach (Racer r in query)
{
 Console.WriteLine("{0} {1}", r);
}
```

The result of this query shows world champions from Brazil ordered by number of wins:

Ayrton Senna, Brazil, starts: 161, wins: 41
Nelson Piquet, Brazil, starts: 204, wins: 23
Emerson Fittipaldi, Brazil, starts: 143, wins: 14

The expression

```
from r in Formula1.GetChampions()
 where r.Country == "Brazil"
 orderby r.Wins descending
 select r;
```

is a LINQ query. The clauses from, where, orderby, descending, and select are predefined keywords in this query.

The query expression must begin with a from clause and end with a select or group clause. In between you can optionally use where, orderby, join, let, and additional from clauses.

> NOTE The variable query just has the LINQ query assigned to it. The query is not performed by this assignment, but rather as soon as the query is accessed using the foreach loop. This is discussed in more detail later in the section “Deferred Query Execution.”

# Extension Methods

The compiler converts the LINQ query to invoke method calls instead of the LINQ query. LINQ offers various extension methods for the IEnumerable<T> interface, so you can use the LINQ query across any collection that implements this interface. An extension method is defined as a static method whose first parameter defines the type it extends, and it is declared in a static class.

Extension methods make it possible to write a method to a class that doesn’t already offer the method at first. You can also add a method to any class that implements a specific interface, so multiple classes can make use of the same implementation.

For example, wouldn’t you like to have a Foo method with the String class? The String class is sealed, so it is not possible to inherit from this class; but you can create an extension method, as shown in the following code:

```
public static class StringExtension
{
 public static void Foo(this string s)
 {
 Console.WriteLine("Foo invoked for {0}", s);
 }
}
```