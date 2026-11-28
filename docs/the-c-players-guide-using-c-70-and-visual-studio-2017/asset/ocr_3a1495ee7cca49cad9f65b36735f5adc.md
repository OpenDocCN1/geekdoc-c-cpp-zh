```
public class Ship : GameObject { }
public class Player
{
    public int ID { get; set; }
    public string UserName { get; set; }
    public string TeamColor { get; set; } // A Color class might be better than string here.
}
```

As you explore the topics in this chapter, you might find it useful to recreate these classes in your own project. Create a `List<GameObject>` and a `List<Player>` and fill the lists with some sample data. This will give you something to run queries on to compare and explore the results. The following might serve as a starting point for that:

```
List<GameObject> gameObjects = new List<GameObject>();
gameObjects.Add(new Ship { ID = 1, X = 0, Y = 0, CurrentHP = 50, MaxHP = 100, PlayerID = 1 });
gameObjects.Add(new Ship { ID = 2, X = 4, Y = 2, CurrentHP = 75, MaxHP = 100, PlayerID = 1 });
gameObjects.Add(new Ship { ID = 3, X = 9, Y = 3, CurrentHP = 0, MaxHP = 100, PlayerID = 2 });
List<Player> players = new List<Player>();
players.Add(new Player { ID = 1, UserName = "Player 1", TeamColor = "Red" });
players.Add(new Player { ID = 2, UserName = "Player 2", TeamColor = "Blue" });
```

# From Clauses

All queries start with a `from` clause. A `from` clause is a generator of sorts, which creates a range variable over the elements in a sequence (any `IEnumerable`).

There's nothing too exciting about them, other than defining a source of information to a query.

A `from` clause is always used to start a query expression and can be used in the middle of a query to introduce additional sources of information. But a lonely `from` clause doesn't form a complete query expression. The following doesn't compile, but it serves the purpose of illustrating the structure of a simple `from` clause:

```
from o in gameObjects
```

A `from` clause introduces a `range variable`. This is a local variable that can be accessed throughout the rest of the query. In many ways, a range variable is like the variable in a `foreach` loop. The variable will take on each value in the sequence, one at a time, as the query is evaluated.

A `from` clause is composed of the `from` keyword, followed by the name of the range variable, followed by the `in` keyword, and then finally the sequence that the range variable belongs to—the data set that will be looked at in this query.

In this `from` clause, the range variable will have the same type as the collection. So if `gameObjects` is a collection of `GameObject`, then the range variable `o` will also be of type `GameObject`.

There is another variation for a `from` clause where you can specify the type of the range variable like this:

```
from Ship s in gameObjects
```

This type can be a more base type or a more derived type as the collection itself. So for example, we could have done `from object o in gameObjects`. That would simply mean we don't care about any `GameObject` specific code, and are OK falling back to a base class.

But as you can see in the example above, we can also specify a more derived type; we've used `Ship` instead of `GameObject`. This will actually work correctly up until the point where the execution of the