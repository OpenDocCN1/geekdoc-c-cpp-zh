# Q53. How can LINQ query results be aggregated?

All aggregation methods process a collection of items and return a single value. LINQ provides a selection of specialized aggregation methods and a very flexible generically named Aggregate method which you can use to implement your own custom aggregation logic.

The simplest aggregation method is Count. It will return the number of items in the given collection:

```
var list = new[] { 1, 2, 3, 4, 5 };
var count = list.Count(); // 5
```

There's an overload available accepting a predicate delegate. In this case, only items matching the predicate will be counted:

```
var count = list.Count(x => x % 2 == 0); // 2
```

The Count method returns an int value. If the result exceeds the maximum supported value of that data type (2^31 - 1 = 2,147,483,647), an OverflowException is thrown.