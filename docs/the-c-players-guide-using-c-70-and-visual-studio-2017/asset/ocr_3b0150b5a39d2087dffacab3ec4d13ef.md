query encounters something that isn't a Ship. So even if gameObjects is a List<GameObject> or IEnumerable<GameObject>, this code only has problems if it encounters something that isn't a Ship.

A from clause gets the query expression started, but isn't a full query expression on its own. So let's continue on to the select clause, and start putting together full query expressions.

# Select Clauses

A select clause is one of two ways to end a query expression (the other being a group clause). A select clause identifies the portion of an object (including the whole object) to be produced as the final results of a query expression.

A minimal (but rather useless) complete query expression combining our from clause with a simple select clause might look like this:

```
IEnumerable<GameObject> all10Objects = from o in gameObjects
select o;
```

This is about as simple as a query expression gets, resulting in our full gameObjects collection, completely unchanged. So let's do another example that is a bit more exciting:

```
IEnumerable<string> results = from o in gameObjects
select o.CurrentHP + "/" + o.MaxHP;
```

A select clause is a powerful tool on its own, allowing you to produce new values from existing ones.

# Where Clauses

While we're able to make query expressions with just from and select clauses, another key type of clause is the where clause. A where clause is used to filter elements in a collection, based on some condition.

Consider the where clause we introduced below, which makes it so we filter to only objects that are "alive" (their CurrentHP is greater than 0):

```
IEnumerable<GameObject> aliveObjects = from o in gameObjects
where o.CurrentHP > 0
select o;
```

A query statement must start with a from clause and must end with a select clause (or a group clause) but in the middle, you can have any number of where clauses.

# Multiple From Clauses

A query statement must start with a from clause, but is also allowed to contain additional from clauses anywhere in the middle as well. The effect of this is similar to two nested foreach loops and essentially produces a sub-query within the main query.

Consider the code below:

```
IEnumerable<string> intersections = from o1 in gameObjects
from o2 in gameObjects
where (o1.Intersects(o2)) // Assumes we have an Intersects method.
select $"{o1.ID} intersects {o2.ID}";
```

The where clause will be performed for each pairing of o1 with each o2.

Multiple from clauses can use the same collection again, or pull in a second collection.