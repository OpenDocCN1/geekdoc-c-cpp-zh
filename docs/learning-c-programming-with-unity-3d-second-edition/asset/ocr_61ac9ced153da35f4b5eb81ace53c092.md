In the above example, we take Puzzle a and multiply it by int b. To make use of the new operator, our code would have to look something like the following:

```
```csharp
Puzzle a = new Puzzle() { x = 1, y = 2, points = 3 };
int b = 3;
Puzzle c = a * b;
Debug.Log("c.x: " + c.x + " c.y: " + c.y + " c.points: " + c.points);
// c.x: 3 c.y: 6 c.points: 9
```
```

In this case, c = a * b; takes the original and then multiplies it by 3 and assigns the new value to c. Another effect of using the * with an int in the override is the ability to use the *= operator.

```
```csharp
c *= 3;
Debug.Log("c.x: " + c.x + " c.y: " + c.y + " c.points: " + c.points);
// c.x: 9 c.y: 18 c.points: 27
```
```

This might bring up the question, can we use += as well?

```
```csharp
public static Puzzle operator +(Puzzle a, int b)
{
    Puzzle p = new Puzzle()
    {
        x = a.x + b,
        y = a.y + b,
        points = a.points + b
    };
    return p;
}
```
```

Using a different set of parameters we can add the ability to add an int to the values of the Puzzle.

```
```csharp
c += 1;
Debug.Log("c.x: " + c.x + " c.y: " + c.y + " c.points: " + c.points);
// c.x: 10 c.y: 19 c.points: 28
```
```

The result of adding 1 to all the values in the Puzzle has the effect you might guess when used. The utility of adding 1 to all three members of Puzzle might be questionable, but certainly it could be used for only the points. The problem with this becomes more apparent once we start using them. If we assumed c += 1 was only to be used to add value to the points we could do such a thing. We could also assume that adding puzzle c += a Vector2Int could just modify two of the parameters in the Puzzle object.

```
```csharp
public static Puzzle operator +(Puzzle a, Vector2Int b)
{
    Puzzle p = new Puzzle()
    {
        x = a.x + b.x,
        y = a.y + b.y,
        points = a.points
    };
    return p;
}
```
```