```
Functional.Map(o => new {
    Date = o.Date,
    Value = Functional.Fold(
        (r, v) => r + v.Product.Price * v.Count,
        0m, o.Lines)
    }, orders));
```

In .NET 3.5, Microsoft picked up on this concept and delivered LINQ. This package contains methods very similar to the Map, Filter, and Fold implementations you've seen. In LINQ, Map is called Select, Filter is called Where, and Fold is called Aggregate. Due to this naming, the functions are even closer to their SQL equivalents and Microsoft clearly wants to focus on this.

For completeness it should be said that LINQ contains a whole lot more than just these three functions. There are lots of other higher order functions, there's integrated language syntax, and there's the great expression-based "translation" system that allows queries to execute against different back ends transparently.

Using LINQ, the previous query could be written in two different ways:

```
var ordersWithValueGreater5Linq1 =
    orders.Select(o => new {
        Date = o.Date,
        Value = o.Lines.Sum(o1 => o1.Product.Price * o1.Count)
    }).Where(t => t.Value > 5.00m);
```

```
var ordersWithValueGreater5Linq2 =
    from t in
    from o in orders
    select new {
        Date = o.Date,
        Value = o.Lines.Sum(o1 => o1.Product.Price * o1.Count)
    }
    where t.Value > 5.00m
    select t;
```

LINQ being as data-centric as it is, many programmers don't realize that the functions Select, Where, and Aggregate are really the equivalent of Map, Filter, and Fold.

There is one main difference between the LINQ implementations and the FCLlib ones: the parameter order. In the context of LINQ, Microsoft had to make these functions extension methods, which makes for a nice chaining syntax, as demonstrated in the ordersWithValueGreater5Linq1 example. But extension methods are restricted in the way that the first parameter must always be of the type that is being extended, in this case IEnumerable<T>. Most languages and runtimes with a functional background use a different parameter order, listing the algorithm — that is, the function that is passed in first and the list last.

The reason for this ordering preference lies in partial application. Parameter order is somewhat important for partial application, because it always works from left to right — Chapter 8 has more information on this in the section "Why Parameter Order Matters."