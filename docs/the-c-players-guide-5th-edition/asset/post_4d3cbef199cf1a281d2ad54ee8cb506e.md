
```
Dictionary<string, Color> namedColors = new Dictionary<string, Color>
{
    ["red"] = new Color(1.0, 0.0, 0.0),
    ["orange"] = new Color(1.0, 0.64, 0.0),
    ["yellow"] = new Color(1.0, 1.0, 0.0),
};
```

## CUSTOM CONVERSIONS

In C#, you can cast between types that don't have a direct inheritance relationship. For example:

```
int a = (int)3.0; // Explicit cast or conversion from a double to an int.
double b = 3; // Implicit cast or conversion from an int to a double.
```

You can define custom conversions for the types you create. Custom conversions are done much like operator overloading but with some differences. To illustrate, let's rename our Point class from earlier to Point2, and then let's also say we have a Point3 with an X, Y, and Z property, for representing a 3D location.

```
public record Point2(double X, double Y);
public record Point3(double X, double Y, double Z);
```

Converting between these two types might be nice. You could even think of a Point2 as a Point3 with a Z coordinate of 0.

We must consider what data may be lost in conversions of this sort. Going from Point2 to Point3 loses nothing. Point3 can carry the X and Y values over and use 0 as the default Z value. But going from Point3 to Point2 will lose the Z component. It is likely reasonable for conversion from Point2 to Point3 to happen automatically. It is likely unreasonable for conversion from Point3 to Point2 to happen automatically. We see the same thing with int and long. Casting from an int to a long happens implicitly, but going the other way requires explicitly stating the cast:

```
int a = 0;
long b = a; // Implicit cast.
int c = (int)b; // Explicit cast.
```

A long can accurately store every possible value that int can hold, so the conversion is safe. An int cannot contain all possible values of a long, so the conversion has risk and must be written out. When defining conversions for Point2 and Point3, we must keep this in mind.

Here is our first conversion, from a Point2 to a Point3:

```
public static implicit operator Point3(Point2 p) => new Point3(p.X, p.Y, 0);
```

A custom conversion is much like an operator (indeed, it is defining the typecasting operator). The two main differences are the implicit keyword and the name Point3. Each operator will be either implicit or explicit. This choice indicates whether the cast can happen automatically (implicit) or must be spelled out (explicit). You list the type to convert to in the position where a name would go. The above is a conversion from Point2 (based on the parameter type) to Point3 (based on the "name").

The body performs the conversion. Like any method, you can use an expression body or a block body.

Custom conversions go into either Point2 or Point3. The types involved in the conversion, so this operator must go into either Point2 or Point3.

With this conversion added to either Point2 or Point3, we can now write code like this:

```
Point2 a = new Point2(1, 2);
Point3 b = a;
```

Even with no inheritance relationship between the two, the conversion from Point2 to Point3 will happen automatically. The compiler will see the need for a conversion, look for an appropriate one, and apply it.

The conversion from Point3 to Point2 loses data, so we define that as an explicit conversion:

```
public static explicit operator Point2(Point3 p) => new Point2(p.X, p.Y);
```

We chose explicit instead of implicit because we do not want somebody to lose data without specifically asking for it.

```
Point3 a = new Point3(1, 2, 3);
Point2 b = (Point2)a;
```

## The Pitfalls of Custom Conversions and Some Alternatives

Custom conversions create new objects, which can have unexpected consequences for reference types. Suppose we make Point3's properties settable and also make this method:

```
void MoveLeft(Point3 p) => p.X--;
```

Consider this usage:

```
Point2 point = new Point2(0, 0);
MoveLeft(point);
```

This code seems reasonable at first glance. point is converted to a Point3 before MoveLeft is called, and then the point is shifted. However, the conversion to a Point3 creates a new object, and it is this new object that is passed to MoveLeft. The original Point2 is unchanged.

Errors like this are hard to notice. Some recommend avoiding custom conversions entirely because of subtle issues like this. When and how to use custom conversions is your choice, but knowing the alternative is useful. We could make this simple method instead:

```
public Point3 ToPoint3() => new Point3(X, Y, 0);
```

This requires us to call ToPoint3(), which is far more likely to raise a red flag:

```
Point2 point = new Point2(0, 0);
MoveLeft(point.ToPoint3());
```

It is more apparent that you are passing a separate object with this code.

You could also define a constructor that does the conversion:

```
public Point3(Point2 p) : this(p.X, p.Y, 0) { }
```

The conversion also stands out more clearly:

```
Point2 point = new Point2(0, 0);
MoveLeft(new Point3(point));
```

Custom conversions are not evil, but keep this consequence in mind as you write them.

## Knowledge Check Operators 25 XP

Check your knowledge with the following questions:

- 1. True/False. Operator overloading allows you to define a new operator such as @.
- 2. True/False. You can overload all C# operators.
- 3. True/False. Operator overloads must be public.

Answers: (1) False (2) False (3) True.

## Challenge Navigating Operand City 100 XP

The City of Operand is a carefully planned city, organized into city blocks, lined up north to south and east to west. Blocks are referred to by their coordinates in the city, as we saw in the Cavern of Objects. The inhabitants of the town use the following three types as they work with the city's blocks:

```
public record BlockCoordinate(int Row, int Column);
public record BlockOffset(int RowOffset, int ColumnOffset);
public enum Direction { North, East, South, West }
```

BlockCoordinate refers to a specific block's location, BlockOffset is for relative distances between blocks, and Direction specifies directions. As we saw with the Cavern of Objects, rows start at 0 at the north end of the city and get bigger as you go south, while columns start at 0 on the west end of the city and get bigger as you go east.

The city has used these three types for a long time, but the problem is that they do not play nice with each other. The town is the steward of three Medallions of Code. They will give each of them to you if you can use them to help make life more manageable. Use the code above as a starting point for what you build.

In exchange for the Medallion of Operators, they ask you to make it easy to add a BlockCoordinate with a Direction and also with a BlockOffset to get new BlockCoordinates. Add operators to BlockCoordinate to achieve this.

### Objectives:

- Use the code above as a starting point.
- Add an addition (+) operator to BlockCoordinate that takes a BlockCoordinate and a BlockOffset as arguments and produces a new BlockCoordinate that refers to the one you would arrive at by starting at the original coordinate and moving by the offset. That is, if we started at (4, 3) and had an offset of (2, 0), we should end up at (6, 3).
- Add another addition (+) operator to BlockCoordinate that takes a BlockCoordinate and a Direction as arguments and produces a new BlockCoordinate that is a block in the direction indicated. If we started at (4, 3) and went east, we should end up at (4, 4).
- Write code to ensure that both operators work correctly.

## Challenge Indexing Operand City 75 XP

In exchange for the Medallion of Indexers, the city asks for the ability to index a `BlockCoordinate` by a number: `Block[0]` for the block's row and `Block[1]` for the block's column. Help them in this quest by adding a get-only indexer to the `BlockCoordinate` class.

### Objectives:

- Add a get-only indexer to `BlockCoordinate` to access items by an index: index 0 is the row, and index 1 is the column.

- Answer this question: Does an indexer provide many benefits over just referring to the `Row` and `Column` properties in this case? Explain your thinking.

## Challenge Converting Directions to Offsets 50 XP

Operanders often use both the `Direction` and the `BlockOffset` in casual communication: “go north” or “go two blocks west and one block south.” However, it would be convenient to convert a direction to a `BlockOffset`. For example, the direction north would become an offset of `{-1, 0}`. Operanders offer you their final medallion, the Medallion of Conversions, if you can add a custom conversion in `BlockOffset` that converts a `Direction` to a `BlockOffset`.

### Objectives:

- Add a custom conversion to `BlockOffset` that converts from `Direction` to `BlockOffset`.

- Answer this question: This challenge didn't call out whether to make the conversion explicit or implicit. Which did you choose, and why?
