
A query expression is processed by repeatedly applying the following translations until no further reductions are possible. The translations are listed in order of application: Each section assumes that the translations in the preceding sections have been performed exhaustively; once exhausted, a section will not later be revisited in the processing of the same query expression.

Assignment to range variables is not allowed in query expressions. However, a C# implementation is permitted to not always enforce this restriction, since this may sometimes not be possible with the syntactic translation scheme presented here.

Certain translations inject range variables with transparent identifiers denoted by *. The special properties of transparent identifiers are discussed further in §7.16.2.7.

## CHRIS SELLS

As much as I like the C# 3.0 query syntax, sometimes it's difficult to keep the translations in my head. Don't feel bad if you occasionally feel the need to write out your queries using the method call syntax. Also, any query methods that you implement yourself will not have language constructs, so sometimes you won't have any choice except to use the method call syntax.

Further, it's completely okay if your peers are writing queries like this:

```
var duluthians = from c in Customers
where c.City == "Duluth"
select c;
```

and you write your queries like this:

```
var duluthians = Customers.where(c => c.City == "Duluth");
```

The second syntax requires no mental translation and works for all extension methods, not just the ones that have been translated into keywords. For example:

```
var tenDuluthites = Customers.Where(c => c.City == "Duluth").Take(10);
```

versus

```
var tenDuluthites = (from c in Customers where c.City ==
"Duluth" select c).Take(10);
```

I'm a simple man, so I prefer the syntax style that always works over what the cool kids are doing these days.

## 7. Expressions

> While additional query methods on IEnumerable<T> are unlikely to be supported by query expressions, one of the beautiful aspects of their definition is the neutrality involved: There's nothing in the specification to dictate what the types should be. This has allowed other frameworks (such as Reactive Extensions and Parallel Extensions) to write query methods against new types and still take advantage of query expression syntax.

### 7.16.2.1 *select* and *GroupBy* Clauses with *Continuations*

A query expression with a continuation

```
from ... into x ...
```

is translated into

```
from x in ( from ... ) ...
```

The translations in the following sections assume that queries have no into continuations.

The example

```
from c in customers

group c by c.Country into g

select new { Country = g.Key, CustCount = g.Count() }
```

is translated into

```
from g in

from c in customers

group c by c.Country

select new { Country = g.Key, CustCount = g.Count() }
```

the final translation of which is

```
customers

.GroupBy(c => c.Country)

.Select(g => new { Country = g.Key, CustCount = g.Count() })
```

> The purpose of a query continuation is to allow further clauses after a select or group clause (which would otherwise terminate the query). After a query continuation, the former range variable, and any variables that were introduced through join or let clauses, are out of scope. In contrast, a let clause acts like a nondestructive select: It keeps the former range variable, and other query variables, in scope. The identifier introduced by a query continuation can be the same as the preceding range variable.

### 7.16.2.2 Explicit Range Variable Types

A from clause that explicitly specifies a range variable type

```
from T x in e
```

is translated into

```
from x in (e).Cast<T>()
```

A join clause that explicitly specifies a range variable type

```
join T x in e on k₁ equals k₂
```

is translated into

```
join x in (e).Cast<T>() on k₁ equals k₂
```

The translations in the following sections assume that queries have no explicit range variable types.

The example

```
from Customer c in customers
where c.City == "London"
select c
```

is translated into

```
from c in customers.Cast<Customer>()
where c.City == "London"
select c
```

the final translation of which is

```
customers.Cast<Customer>().Where(c => c.City == "London")
```

Explicit range variable types are useful for querying collections that implement the non-generic IEnumerable interface, but not the generic IEnumerable<T> interface. In the example above, this would be the case if customers were of type ArrayList.

### 7.16.2.3 Degenerate Query Expressions

A query expression of the form

```
from x in e select x
```

is translated into

```
(e).Select(x => x)
```

The example

```
from c in customers
select c
```

is translated into

```
customers.Select(c => c)
```

A degenerate query expression is one that trivially selects the elements of the source. A later phase of the translation removes degenerate queries introduced by other translation steps by replacing them with their source. It is important, however, to ensure that the result of a query expression is never the source object itself, as that would reveal the type and identity of the source to the client of the query. Therefore this step protects degenerate queries written directly in source code by explicitly calling Select on the source. It is then up to the implementers of Select and other query operators to ensure that these methods never return the source object itself.

### 7.16.2.4 from, let, where, join, and orderby Clauses

> JOSEPH ALBAHARI The cumbersome-looking translations in this section are what make query syntax really useful: They eliminate the need to write out cumbersome queries by hand. Without this problem, there might have been little justification for introducing query expression syntax into C# 3.0, given the capabilities of lambda expressions and extension methods.
>
> The common theme in the more complex translations is the process of projecting into a temporary anonymous type so as to keep the former range variable in scope following a let, from, or join clause.

### A query expression with a second from clause followed by a select clause

```
from x1 in e1,
from x2 in e2
select v
```

is translated into

```
(e1).SelectMany(x1 => e2, (x1, x2) => v)
```

### A query expression with a second from clause followed by something other than a select clause

```
from x1 in e1,
from x2 in e2,
...
```

is translated into

```
from * in (e1).SelectMany(x1 => e2, (x1, x2) => new { x1, x2 })
```

### A query expression with a let clause

```
from x in e
let y = f
...
```

is translated into

```
from * in (e).Select(x => new { x, y = f })
...
```

### A query expression with a where clause

```
from x in e
where f
...
```

is translated into

```
from x in (e).Where(x => f)
...
```

### A query expression with a join clause without an into followed by a select clause

```
from x1 in e1,
join x2 in e2 on k1 equals k2,
select v
```

is translated into

```
(e1).Join(e2, x1 => k1, x2 => k2, (x1, x2) => v)
```

### A query expression with a join clause without an into followed by something other than a select clause

```
from x1 in e1,
join x2 in e2 on k1 equals k2,
...
```

is translated into

```
from * in (e1).Join(e2, x1 => k1, x2 => k2, (x1, x2) => new { x1, x2 })
...
```

### A query expression with a join clause with an into followed by a select clause

```
from x1 in e1
join x2 in e2 on k1 equals k2 into g
select v
```

is translated into

```
(e1).GroupJoin(e2, x1 => k1, x2 => k2, (x1, g) => v)
```

### A query expression with a join clause with an into followed by something other than a select clause

```
from x1 in e1
join x2 in e2 on k1 equals k2 into g
...
```

is translated into

```
from * in (e1).GroupJoin(e2, x1 => k1, x2 => k2, (x1, g) => new { x1, g })
```

### A query expression with an orderby clause

```
from x in e
orderby k1, k2, ..., kn
...
```

is translated into

```
from x in (e).
OrderBy(x => k1).
ThenBy(x => k2).
...
ThenBy(x => kn)
...
```

If an ordering clause specifies a descending direction indicator, an invocation of OrderByDescending or ThenByDescending is produced instead.

The following translations assume that there are no let, where, join, or orderby clauses, and no more than the one initial from clause in each query expression.

The example

```
from c in customers
from o in c.Orders
select new { c.Name, o.OrderID, o.Total }
```

is translated into

```
customers.SelectMany(c => c.Orders, (c, o) => new { c.Name, o.OrderID, o.Total })
```
