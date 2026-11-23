with a yield statement. The returned value can be accessed with the Current property and is set to the enumerator variable for the next loop:

```
var game = new GameMoves();
IEnumerator enumerator = game.GetEnumerator();
while (enumerator.MoveNext())
{
    enumerator = enumerator.Current as IEnumerator;
}
```

The output of this program shows alternating moves until the last move:

+   Cross, move 0
+   Circle, move 1
+   Cross, move 3
+   Circle, move 2
+   Cross, move 4
+   Circle, move 5
+   Cross, move 6
+   Circle, move 7
+   Cross, move 8

# TUPLES

Whereas arrays combine objects of the same type, tuples can combine objects of different types. Tuples have their origin in functional programming languages such as F# where they are used often. With the .NET Framework, tuples are available for all .NET languages.

The .NET Framework defines eight generic Tuple classes (since version 4.0) and one static Tuple class that act as a factory of tuples. The eight generic classes support a different number of elements -- e.g., Tuple<T1> contains one element, Tuple<T1, T2> contains two elements, and so on.

The method Divide() demonstrates returning a tuple with two members: Tuple<int, int>. The parameters of the generic class define the types of the members, which are both integers. The tuple is created with the static Create() method of the static Tuple class. Again, the generic parameters of the Create() method define the type of tuple that is instantiated. The newly created tuple is initialized with the result and reminder variables to return the result of the division (file TupleSample/Program.cs):

```
public static Tuple<int, int> Divide(int dividend, int divisor)
{
    int result = dividend / divisor;
    int reminder = dividend % divisor;
    return Tuple.Create<int, int>(result, reminder);
}
```

The following example demonstrates invoking the Divide() method. The items of the tuple can be accessed with the properties Item1 and Item2:

```
var result = Divide(5, 2);
Console.WriteLine("result of division: {0}, reminder: {1}",
    result.Item1, result.Item2);
```

If you have more than eight items that should be included in a tuple, you can use the Tuple class definition with eight parameters. The last template parameter is named TRest to indicate that you must pass a tuple itself. That way you can create tuples with any number of parameters.