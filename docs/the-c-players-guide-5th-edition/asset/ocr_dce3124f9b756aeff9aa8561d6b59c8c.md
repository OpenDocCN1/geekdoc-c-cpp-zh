We can place that into a tuple with a row and a column:

```
var tile = (Row: 2, Column: 4, Type: TileType.Grass);
```

And here is a tuple with 16 elements to show a much bigger tuple, representing a 4×4 matrix— something often used in games:

```
var matrix = (M11: 1, M12: 0, M13: 0, M14: 0,
    M21: 0, M22: 1, M23: 0, M24: 0,
    M31: 0, M32: 0, M33: 1, M34: 0,
    M41: 0, M42: 0, M43: 0, M44: 1);
```

(Perhaps an array would be better for that last one?)

And finally, let’s look at an example that creates and returns an array of (string, int, int) tuples to create the full scoreboard we introduced at the beginning of this level:

```
(string Name, int Points, int Level)[] CreateHighScores()
{
    return new (string, int, int)[]
    {
        ("R2-D2", 12420, 15),
        ("C-3PO", 8543, 9),
        ("GONK", -1, 1),
    };
}
```

The above code creates a fixed list of scores, but in a real-world situation, we’d probably store these in a file and load them from there (Level 39).

# ## DECONSTRUCTING TUPLES

We have seen many examples of creating tuples. Let’s look at the opposite. Suppose you have the following tuple:

```
var score = (Name: "R2-D2", Points: 12420, Level: 15);
```

The simplest way to grab data out of a tuple is just to reference the item by name:

```
string playerName = score.Name;
```

When you only need a single item from the tuple, this is a good way to do it.

But there is a way to take all of the parts of a tuple and place them each into separate variables all at once. This is called deconstruction or unpacking. It is done by listing each of the variables to store the deconstructed tuple in parentheses:

```
string name;
int points;
int level;
```

```
(name, points, level) = score;
Console.WriteLine($"{name} reached level {level} with {points} points.");
```

The highlighted line copies each item in the tuple to their respective variables.

You can declare new variables at the same time, so we could also have written the above code like this: