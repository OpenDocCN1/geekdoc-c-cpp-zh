
## LEVEL 41

### OPERATOR OVERLOADING

### Speedrun

- Operator overloading lets you define how certain operators work for types you make: +, -, *, /, %, ++, --, ==, !=, <=, >=, <, >. For example: `public static Point operator +(Point p1, Point p2) => new Point(p1.X + p2.X, p1.Y + p2.Y);`
- All operators must be public and static.
- Indexers let you define how the indexing operator works for your type with property-like syntax: `public double this[int index] { get => items[index]; set => items[index] = value; }`
- Custom conversions allow the system to cast to or from your type: `public static implicit operator Point3(Point2 p) => new Point3(p.X, p.Y, 0);`
- Custom conversions can be implicit or explicit. Use `implicit` when no data is lost; use `explicit` when data is lost.

The built-in types have some features that our types have been missing so far. For example, with `int`, you can do addition with the `+` operator:

```csharp
int a = 2;
int b = 3;
int c = a + b;
```

With arrays, lists, and dictionaries, you can use the indexing operator:

```csharp
int[] numbers = new int[] { 1, 2, 3 };
numbers[1] = 88;
Console.WriteLine(numbers[1]);
```

And you can cast from certain types to others. This code casts a `char` to a `short`:

```csharp
char theLetterA = 'a';
short theNumberA = (short)theLetterA;
```

You can define how operators, indexers, and casting conversions work for the types you create. That is the topic of this level.

### OPERATOR OVERLOADING

We have encountered many different operators in our journey. You can define how some of these operators work for new types you make. Defining how these operators work is called *operator overloading*. For example, the **string** class has done this with **+** to allow things like `"Hello" + "World!"`.

You cannot overload all operators, but most work. For example, you can overload your typical math operators: +, -, *, /, and %, the unary + and − (the positive and negative signs), as well as ++ and --. You can also overload the relational operators (>, <, >=, <=, == and !=), but these must be done in matching pairs. If you overload == you must also overload !=, and same with < and >, or >= and <=. You cannot directly overload the compound assignment operators (+=, -=, etc.), but when you overload +, += is automatically handled for you. You cannot overload the indexing operator ([ ]) as described in this section, but you can use an indexer as described in the next section instead.

You cannot invent new operators in C#. I'd like to create what I call the *marketing operator*, <=>, for those times when "you could save up to 15% or more by switching" (*savings* <=> 0.15). Alas, that is not possible. (But you can always make a method.)

### Defining an Operator Overload

Before we overload an operator, we need a class where an operator makes sense. We will use the following **Point** record here, but you can overload operators on any class or structure.

```csharp
public record Point(double X, double Y); // Could have also made a simple class.
```

The math world has a clear-cut definition for adding points together: you add each corresponding component together. Given the points at **(2, 3)** and **(1, 8)**, addition is done like so: **(2+1, 3+8)** or **(3, 11)**. Defining this in code looks like this:

```csharp
public record Point(double X, double Y)
{
    public static Point operator +(Point a, Point b) =>
        new Point(a.X + b.X, a.Y + b.Y);
}
```

Operators are essentially a special kind of static method. They must be marked both **public** and **static**, and you cannot define operators in unrelated types. At least one of the parameters must match the type you are putting the operator in.

What distinguishes an operator from a simple static method is the **operator** keyword and the operator’s symbol instead of a name.

The above code uses an expression body, but it can also use a block body like any method. With this operator defined, we can put it to use:

```csharp
Point a = new Point(2, 3);
Point b = new Point(1, 8);

Point result = a + b;
Console.WriteLine($"{result.X}, {result.Y}");
```

Let’s do a second example: scalar multiplication. Scalar multiplication is when we take a point and multiply it by a number. It has the effect of scaling the point by the amount indicated by the number. The point (1, 3) multiplied by 3 results in the point (1*3, 3*3) or (3, 9).

```csharp
public static Point operator *(Point p, double scalar) =>
    new Point(p.X * scalar, p.Y * scalar);
```

```csharp
public static Point operator *(double scalar, Point p) => p * scalar;
```

I have defined two * operators rather than one. More on that in a second, but these two operators allow us to do this:

```csharp
Point p = new Point(1, 3);
Point q = p * 3;
Point r = 3 * p;
```

When operators use different types, order often matters. If you want to support both orderings, you must define the operator twice, once for each order. One can call the other, so you don’t have to copy and paste the code. If we left off the second definition, the class would support p * 3 but not 3 * p.

If you are defining one of the unary operators, your operator would have just a single parameter, such as this negation operator:

```csharp
public static Point operator -(Point p) => new Point(-p.X, -p.Y);
```

### When to Overload Operators

In any situation where you might overload an operator, you could also choose to use a method instead. How do you decide which to use? Use the version that makes your code the most understandable. The syntax around using operators is very concise (a - b is far shorter than a.Subtract(b)), but it only helps understandability if the meaning of subtraction for your type is intuitive.

## INDEXERS

You can define how the indexing operator ([ ]) works with your class by making one or more indexers. These have some commonality with operators but have more in common with properties. In some ways, they are like a property with a parameter, and some people refer to them as parameterful properties. (That’s a mouthful; I prefer indexer.)

Here’s an example indexer in a simple Pair class:

```csharp
public class Pair
{
    public int First { get; set; }
    public int Second { get; set; }
    public double this[int index]
    {
        get
        {
            if (index == 0) return First;
            else return Second;
        }
        set
        {
            if (index == 0) First = value;
            else Second = value;
        }
    }
}
```

You can see the similarities between this and a property. Both have getters and setters, and both have that implicit `value` parameter in the setter, etc. The only real difference is that you also have access to the parameters defined in the square brackets—your index variables. The index variable is accessible in both the getter and the setter.

An indexer need not be limited to just **ints**. The following lets you use 'a' and 'b':

```csharp
public double this[char letter]
{
    get
    {
        if (letter == 'a') return First;
        else return Second;
    }
    set
    {
        if (letter == 'a') First = value;
        else Second = value;
    }
}
```

In this case, I'd generally recommend just using the **First** and **Second** properties, but an indexer makes a lot of sense when the allowed indices are large or not known ahead of time.

An indexer can also have multiple parameters. The following indexer lets you access items in a 2D grid of numbers (a matrix):

```csharp
public int this[int row, int column]
{
    // ...
}
```

A type can define as many indexers as needed, as long as they have different parameters.

### Index Initializer Syntax

Any type that defines an indexer can take advantage of *index initializer syntax*. Like object initializer syntax, you can use this to set up an object through its indexers:

```csharp
Pair p = new Pair()
{
    [0] = 1,
    [1] = -4
};
```

The above code is virtually the same as this:

```csharp
Pair p = new Pair();
p[0] = 1;
p[1] = -4;
```

Perhaps a better illustration of this syntax is the **Dictionary** class. The code below uses index initializer syntax to set up a dictionary of colors based on their name:
