
```
public IEnumerable<string> Reverse()
{
    for (int i = 3; i >= 0; i--)
    {
        yield return names[i];
    }
}
```

```
public IEnumerable<string> Subset(int index, int length)
{
    for (int i = index; i < index + length; i++)
    {
        yield return names[i];
    }
}
```

> NOTE The default iteration supported by a class is the GetEnumerator method, which is defined to return IEnumerator. Named iterations return IEnumerable.

The client code to iterate through the string array first uses the GetEnumerator method, which you don't have to write in your code because it is used by default with the implementation of the foreach statement. Then the titles are iterated in reverse, and finally a subset is iterated by passing the index and number of items to iterate to the Subset method (code file YieldSample/Program.cs):

```
var titles = new MusicTitles();
foreach (var title in titles)
{
    Console.WriteLine(title);
}
Console.WriteLine();
Console.WriteLine("reverse");
foreach (var title in titles.Reverse())
{
    Console.WriteLine(title);
}
Console.WriteLine();
Console.WriteLine("subset");
foreach (var title in titles.Subset(2, 2))
{
    Console.WriteLine(title);
}
```

## Returning Enumerators with Yield Return

With the yield statement you can also do more complex things, such as return an enumerator from yield return. Using the following Tic-Tac-Toe game as an example, players alternate putting a cross or a circle in one of nine fields. These moves are simulated by the GameMoves class. The methods Cross and Circle are the iterator blocks for creating iterator types. The variables cross and circle are set to Cross and Circle inside the constructor of the GameMoves class. By setting these fields, the methods are not invoked, but they are set to the iterator types that are defined with the iterator blocks. Within the Cross iterator block, information about the move is written to the console and the move number is incremented. If the move number is higher than 8, the iteration ends with yield break; otherwise, the enumerator object of the circle yield type is returned with each iteration. The Circle iterator block is very similar to the Cross iterator block; it just returns the cross iterator type with each iteration (code file YieldSample/GameMoves.cs);

```
public class GameMoves
{
    private IEnumerator _cross;
    private IEnumerator _circle;
    public GameMoves()
    {
        _cross = Cross();
        _circle = Circle();
    }
    private int _move = 0;
    const int MaxMoves = 9;
    public IEnumerator Cross()
    {
        while (true)
        {
            Console.WriteLine($"{nameof(Cross)}, move {_move}");
            if (++_move >= MaxMoves)
            {
                yield break;
            }
            yield return _circle;
        }
    }
    public IEnumerator Circle()
    {
        while (true)
        {
            Console.WriteLine($"{nameof(Circle)}, move {_move}");
            if (++_move >= MaxMoves)
            {
                yield break;
            }
            yield return _cross;
        }
    }
}
```

From the client program, you can use the class GameMoves as follows. The first move is set by setting enumerator to the enumerator type returned by game.Cross. In a while loop, enumerator.MoveNext is called. The first time this is invoked, the Cross method is called, which returns the other enumerator with a yield statement. The returned value can be accessed with the Current property and is set to the enumerator variable for the next loop:

```
var game = new GameMoves();
IEnumerator enumerator = game.Cross();
while (enumerator.MoveNext())
{
    enumerator = enumerator.Current as IEnumerator;
}
```

The output of this program shows alternating moves until the last move:

```
Cross, move 0
Circle, move 1
Cross, move 2
Circle, move 3
Cross, move 4
Circle, move 5
Cross, move 6
Circle, move 7
Cross, move 8
```

## STRUCTURAL COMPARISON

Arrays as well as tuples implement the interfaces IStructuralEquatable and IStructuralComparable. These interfaces compare not only references but also the content. This interface is implemented explicitly, so it is necessary to cast the arrays and tuples to this interface on use. IStructuralEquatable is used to compare whether two tuples or arrays have the same content; IStructuralComparable is used to sort tuples or arrays.

> NOTE Tuples are discussed in Chapter 13.

With the sample demonstrating IStructuralEquatable, the Person class implementing the interface IEquatable is used. IEquatable defines a strongly typed Equals method where the values of the FirstName and LastName properties are compared (code file StructuralComparison/Person.cs):

```
public class Person : IEquatable<Person>
{
    public int Id { get; }
    public string FirstName { get; }
    public string LastName { get; }

    public Person(int id, string firstName, string lastName)
    {
        Id = id;
        FirstName = firstName;
        LastName = lastName;
    }

    public override string ToString() => $"{Id}, {FirstName} {LastName}";

    public override bool Equals(object obj)
    {
        if (obj == null)
        {
            return base.Equals(obj);
        }
        return Equals(obj as Person);
    }

    public override int GetHashCode() => Id.GetHashCode();

    public bool Equals(Person other)
    {
        if (other == null)
        {
            return base.Equals(other);
        }
        return Id == other.Id && FirstName == other.FirstName &&
               LastName == other.LastName;
    }
}
```

Now two arrays containing Person items are created. Both arrays contain the same Person object with the variable name janet, and two different Person objects that have the same content. The comparison operator != returns true because there are indeed two different arrays referenced from two variable names, people1 and people2. Because the Equals method with one parameter is not overridden by the Array class, the same happens as with the == operator to compare the references, and they are not the same (code file StructuralComparer/Program.cs):

```
var janet = new Person("Janet", "Jackson");
Person[] people1 = {
    new Person("Michael", "Jackson"),
    janet
};
Person[] people2 = {
    new Person("Michael", "Jackson"),
    janet
};
if (people1 == people2)
{
    Console.WriteLine("not the same reference");
}
```

Invoking the Equals method defined by the IStructuralEquatable interface—that is, the method with the first parameter of type object and the second parameter of type IEqualityComparer—you can define how the comparison should be done by passing an object that implements IEqualityComparer<T>. A default implementation of the IEqualityComparer is done by the EqualityComparer<T> class. This implementation checks whether the type implements the interface IEquatable, and invokes IEquatable.Equals if it does. If the type does not implement IEquatable, the Equals method from the base class Object is invoked to do the comparison.

Person implements IEquatable<Person>, where the content of the objects is compared, and the arrays indeed contain the same content:

```
if ((people1 as IStructuralEquatable).Equals(people2,
    EqualityComparer<Person>.Default))
{
    Console.WriteLine("the same content");
}
```

## SPANS

For a fast way to access managed or unmanaged continuous memory, you can use the Span<T> struct. One example where Span<T> can be used is an array; the Span<T> struct holds continuous memory behind the scenes. Another example is a long string. Using Span<T> with strings is covered in Chapter 9, “Strings and Regular Expressions.”

Using Span<T>, you can directly access array elements. The elements of the array are not copied, but they can be used directly, which is faster than a copy.

In the following code snippet, first a simple int array is created and initialized. A Span<int> object is created, invoking the constructor and passing the array to the Span<int>. The Span<T> type offers an indexer, and thus the elements of the Span<T> can be accessed using this indexer. Here, the second element is changed to the value 11. Because the array arr is referenced from the span, the second element of the array is changed by changing the Span<T> element (code file SpanSample/Program.cs):

```
private static Span<int> IntoSpans()
{
    int[] arr1 = { 1, 4, 5, 11, 13, 18 };
    var span1 = new Span<int>(arr1);
    span1[1] = 11;
    Console.WriteLine($"arr1[1] is changed via span1[1]: {arr1[1]}");
    return span1;
}
```
