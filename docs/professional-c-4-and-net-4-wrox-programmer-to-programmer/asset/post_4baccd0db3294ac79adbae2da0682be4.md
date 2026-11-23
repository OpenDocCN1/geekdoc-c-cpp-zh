
the `IEnumerator` interface. The interface `IEnumerator` then is used by the `foreach` statement to iterate through the collection.

> The `GetEnumerator()` method is defined with the interface `IEnumerable`. The `foreach` statement doesn't really need this interface implemented in the collection class. It's enough to have a method with the name `GetEnumerator()` that returns an object implementing the `IEnumerator` interface.

## IEnumerator Interface

![](img/70ec1e507fa16a933b9a183760a019c9_202_0.png)

FIGURE 6-7

The `foreach` statement uses the methods and properties of the `IEnumerator` interface to iterate all elements in a collection. For this, `IEnumerator` defines the property `Current` to return the element where the cursor is positioned, and the method `MoveNext()` to move to the next element of the collection. `MoveNext()` returns true if there's an element, and false if no more elements are available.

The generic version of this interface `IEnumerator<T>` derives from the interface `IDisposable` and thus defines a `Dispose()` method to clean up resources allocated by the enumerator.

> The `IEnumerator` interface also defines the `Reset()` method for COM interoperability. Many .NET enumerators implement this by throwing an exception of type `NotSupportedException`.

## foreach Statement

The C# `foreach` statement is not resolved to a `foreach` statement in the IL code. Instead, the C# compiler converts the `foreach` statement to methods and properties of the `IEnumerator` interface. Here's a simple `foreach` statement to iterate all elements in the `persons` array and to display them person by person:

```
foreach (var p in persons)
{
    Console.WriteLine(p);
}
```

The `foreach` statement is resolved to the following code segment. First, the `GetEnumerator()` method is invoked to get an enumerator for the array. Inside a while loop — as long as `MoveNext()` returns true — the elements of the array are accessed using the `Current` property:

```
IEnumerator<Person> enumerator = persons.GetEnumerator();
while (enumerator.MoveNext())
{
    Person p = enumerator.Current;
    Console.WriteLine(p);
}
```

## yield Statement

Since the first release of C#, it has been easy to iterate through collections by using the foreach statement. With C# 1.0, it was still a lot of work to create an enumerator. C# 2.0 added the yield statement for creating enumerators easily. The yield return statement returns one element of a collection and moves the position to the next element, and yield break stops the iteration.

The next example shows the implementation of a simple collection using the yield return statement. The class HelloCollection contains the method GetEnumerator(). The implementation of the GetEnumerator() method contains two yield return statements where the strings Hello and World are returned:

```
using System;
using System.Collections;

namespace Wrox.ProCSharp.Arrays
{
   public class HelloCollection
   {
      public IEnumerator<string> GetEnumerator()
      {
         yield return "Hello";
         yield return "World";
      }
   }
}
```

> A method or property that contains yield statements is also known as an iterator block. An iterator block must be declared to return an IEnumerable or IEnumerator interface, or the generic versions of these interfaces. This block may contain multiple yield return or yield break statements; a return statement is not allowed.

Now it is possible to iterate through the collection using a foreach statement:

```
public void HelloWorld()
{
   var helloCollection = new HelloCollection();
   foreach (var s in helloCollection)
   {
      Console.WriteLine(s);
   }
}
```

With an iterator block the compiler generates a yield type, including a state machine, as shown with the following code segment. The yield type implements the properties and methods of the interfaces IEnumerable and IDisposable. In the sample, you can see the yield type as the inner class Enumerator. The GetEnumerator() method of the outer class instantiates and returns a new yield type. Within the yield type, the variable state defines the current position of the iteration and is changed every time the method MoveNext() is invoked. MoveNext() encapsulates the code of the iterator block and sets the value of the current variable so that the Current property returns an object depending on the position.

```csharp
public class HelloCollection
{
    public IEnumerator GetEnumerator()
    {
        return new Enumerator(0);
    }

    public class Enumerator : IEnumerator<string>, IEnumerator, IDisposable
    {
        private int state;
        private string current;

        public Enumerator(int state)
        {
            this.state = state;
        }

        bool System.Collections.IEnumerator.MoveNext()
        {
            switch (state)
            {
                case 0:
                    current = "Hello";
                    state = 1;
                    return true;
                case 1:
                    current = "World";
                    state = 2;
                    return true;
                case 2:
                    break;
            }

            return false;
        }

        void System.Collections.IEnumerator.Reset()
        {
            throw new NotSupportedException();
        }

        string System.Collections.Generic.IEnumerator<string>.Current
        {
            get
            {
                return current;
            }
        }

        object System.Collections.IEnumerator.Current
        {
            get
            {
                return current;
            }
        }

        void IDisposable.Dispose()
        {
        }
    }
}
```

Remember that the yield statement produces an enumerator, and not just a list that is filled with items. This enumerator is invoked by the foreach statement. As item by item is accessed from the foreach, the enumerator is accessed. This makes it possible to iterate through huge amounts of data without reading all the data into memory in one turn.

## Different Ways to Iterate Through Collections

In a slightly larger and more realistic way than the Hello World example, you can use the yield return statement to iterate through a collection in different ways. The class MusicTitles allows iterating the titles in a default way with the GetEnumerator() method, in reverse order with the Reverse() method, and to iterate through a subset with the Subset() method:

```
public class MusicTitles
{
    string[] names = { "Tubular Bells", "Hergest Ridge*", "Ommadawn",
        "Platinum" };

    public IEnumerator<string> GetEnumerator()
    {
        for (int i = 0; i < 4; i++)
        {
            yield return names[i];
        }
    }

    public IEnumerable<string> Reverse()
    {
        for (int i = 3; i >= 0; i--)
        {
            yield return names[i];
        }
    }

    public IEnumerable<string> Subset(int index, int length)
    {
        for (int i = index; i < index + length; i++)
        {
            yield return names[i];
        }
    }
}
```

code snippet YieldDemo/Program.cs

The default iteration that's supported by a class is the GetEnumerator() method that is defined to return IEnumerator. Named iterations return IEnumerable.

The client code to iterate through the string array first uses the GetEnumerator() method, which you don't have to write in your code because this one is used by default. Then the titles are iterated in reverse, and finally a subset is iterated by passing the index and number of items to iterate to the Subset() method:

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

With the yield statement you can also do more complex things, for example, returning an enumerator from yield return.

With the TicTacToe game, players alternate putting a cross or a circle in one of nine fields. These moves are simulated by the GameMoves class. The methods Cross() and Circle() are the iterator blocks for creating iterator types. The variables cross and circle are set to Cross() and Circle() inside the constructor of the GameMoves class. By setting these fields the methods are not invoked, but they are set to the iterator types that are defined by the iterator blocks. Within the Cross() iterator block, information about the move is written to the console and the move number is incremented. If the move number is higher than 8, the iteration ends with yield break; otherwise, the enumerator object of the circle yield type is returned with each iteration. The Circle() iterator block is very similar to the Cross() iterator block; it just returns the cross iterate type with each iteration.

```
public class GameMoves
{
    private IEnumerator cross;
    private IEnumerator circle;

    public GameMoves()
    {
        cross = Cross();
        circle = Circle();
    }

    private int move = 0;
    const int MaxMoves = 9;

    public IEnumerator Cross()
    {
        while (true)
        {
            Console.WriteLine("Cross, move {0}", move);
            if (++move >= MaxMoves)
                yield break;
            yield return circle;
        }
    }

    public IEnumerator Circle()
    {
        while (true)
        {
            Console.WriteLine("Circle, move {0}", move);
            if (++move >= MaxMoves)
```
