

## 列表

For resizable lists, .NET offers the generic class `List<T>`. This class implements the `IList`, `ICollection`, `IEnumerable`, `IList<T>`, `ICollection<T>`, and `IEnumerable<T>` interfaces.

The following examples use the members of the class `Racer` as elements to be added to the collection to represent a Formula-1 racer. This class has five properties: `Id`, `FirstName`, `LastName`, `Country`, and the number of `Wins`. With the constructors of the class, the name of the racer and the number of wins can be passed to the members. The method `ToString` is overridden to return the name of the racer. The class `Racer` also implements the generic interface `IComparable<T>` for sorting racer elements and `IFormattable` (code file `Lists/Racer.cs`):

```
public class Racer : IComparable<Racer>, IFormattable
{
    public int Id { get; }
    public string FirstName { get; }
    public string LastName { get; }
    public string Country { get; }
    public int Wins { get; }

    public Racer(int id, string firstName, string lastName, string country)
    {
        this(id, firstName, lastName, country, wins: 0)
    }

    public Racer(int id, string firstName, string lastName, string country, int wins)
    {
        Id = id;
        FirstName = firstName;
        LastName = lastName;
        Country = country;
        Wins = wins;
    }

    public override string ToString() => $"{FirstName} {LastName}";

    public string ToString(string format, IFormatProvider formatProvider)
    {
        if (format == null || format == "N");
        switch (format.ToUpper())
        {
            case "W": // name
            case "P": // first name
            case "F": // last name
            case "L": // last name
            case "C": // country
            case "": // ToString()
            return $"{FirstName} {LastName}, Wins: {Wins}";
            case "C": // country
            return $"{ToString()}, Country: {Country}";
            case "W": // All
            case "": // ToString()
            return $"{ToString()}, Country: {Country} Wins: {Wins}";
            default:
            throw new FormatException(String.Format(formatProvider,
            $"Format {format} is not supported");
        }
    }

    public string ToString(string format) => ToString(format, null);
}
```

```
public int CompareTo(Racer other)
{
    int compare = LastName.CompareTo(other?.LastName) ?? -1;
    if (compare == 0)
    {
        return FirstName?.CompareTo(other?.FirstName) ?? -1;
    }
    return compare;
}
```

## Creating Lists

You can create list objects by invoking the default constructor. With the generic class `List<T>`, you must specify the type for the values of the list with the declaration. The following code shows how to declare a `List<T>` with `int` and a list of `Racer` elements. `ArrayList` is a non-generic list that accepts any `Object` type for its elements.

Using the default constructor creates an empty list. As soon as elements are added to the list, the capacity of the list is extended to allow 4 elements. If the fifth element is added, the list is resized to allow 8 elements. If 8 elements are not enough, the list is resized again to contain 16 elements. With every resize the capacity of the list is doubled.

```
var intList = new List<int>();
var racers = new List<Racer>();
```

When the capacity of the list changes, the complete collection is reallocated to a new memory block. With the implementation of `List<T>`, an array of type `T` is used. With reallocation, a new array is created, and `Array.Copy` copies the elements from the old array to the new array. To save time, if you know the number of elements in advance, that should be in the list; you can define the capacity with the constructor. The following example creates a collection with a capacity of 10 elements. If the capacity is not large enough for the elements added, the capacity is resized to 20 and then to 40 elements—doubled again:

```
List<int> initList = new List<int>(10);
```

You can get and set the capacity of a collection by using the `Capacity` property:

```
intList.Capacity = 20;
```

The capacity is not the same as the number of elements in the collection. The number of elements in the collection can be read with the `Count` property. Of course, the capacity is always larger or equal to the number of items. As long as no element was added to the list, the count is 0:

```
Console.WriteLine(intList.Count);
```

If you are finished adding elements to the list and don't want to add any more, you can get rid of the unneeded capacity by invoking the `TrimExcess` method; however, because the relocation takes time, `TrimExcess` has no effect if the item count is more than 90 percent of capacity:

```
intList.TrimExcess();
```

## Collection Initializers

You can also assign values to collections using collection initializers. The syntax of collection initializers is similar to array initializers, which are explained in Chapter 7. With a collection initializer, values are assigned to the collection within curly brackets at the time the collection is initialized:

```
var intList = new List<int>() { 1, 2};
var stringList = new List<string>() { "one", "two" };
```

> NOTE Collection initializers are not reflected within the IL code of the compiled assembly. The compiler converts the collection initializer to invoke the `Add` method for every item from the initializer list.

## Adding Elements

You can add elements to the list with the `Add` method, shown in the following example. The generic instantiated type defines the parameter type of the `Add` method:

```
var intList = new List<int>();
intList.Add(1);
intList.Add(2);
var stringList = new List<string>();
stringList.Add("one");
stringList.Add("two");
```

The variable `racers` is defined as type `List<Racer>`. With the `new` operator, a new object of the same type is created. Because the class `List<T>` was instantiated with the concrete class `Racer`, now only `Racer` objects can be added with the `Add` method. In the following sample code, five `Formula-1` racers are created and added to the collection. The first three are added using the collection initializer, and the last two are added by explicitly invoking the `Add` method (code file `ListSamples/Program.cs`):

```
var graham = new Racer(7, "Graham", "Hill", "UK", 14);
var emerson = new Racer(13, "Emerson", "Fittipaldi", "Brazil", 14);
var mario = new Racer(16, "Mario", "Andretti", "USA", 12);
var niki = new List<Racer> { new Racer(27) { "Niki", "Lauda", "Austria", 25 },
new Racer(22) { "Jochen", "Rindt", "Austria", 6 },
new Racer(22, "Ayrton", "Senna", "Brazil", 41) };
racers.Add(new Racer(27, "Mika", "Hakkinen", "Finland", 20));
```

With the `AddRange` method of the `List<T>` class, you can add multiple elements to the collection at once. The method `AddRange` accepts an `IEnumerable<T>` class, so you can also pass an array as shown here (code file `ListSamples/Program.cs`):

```
racers.AddRange(new Racer[] {
new Racer(4, "Niki", "Lauda", "Austria", 25),
new Racer(22, "Alain", "Prost", "France", 51) });
```

> NOTE The collection initializer can be used only during declaration of the collection. The `AddRange` method can be invoked after the collection is initialized. In case you get the data dynamically after creating the collection, you need to invoke `AddRange`.

If you know some elements to the collection when instantiating the list, you can also pass any object that implements `IEnumerable<T>` to the constructor of the class. This is very similar to the `AddRange` method (code file `ListSamples/Program.cs`):

```
var racers = new List<Racer>() {
new Racer() {
new Racer(12, "Jochen", "Rindt", "Austria", 6),
new Racer(22, "Ayrton", "Senna", "Brazil", 41) });
```

## Inserting Elements

You can insert elements at a specified position with the Insert method (code file `ListSamples/Program.cs`):

```
racers.Insert(3, new Racer(6, "Phil", "Hill", "USA", 3));
```

The method InsertRange offers the capability to insert a number of elements, similar to the AddRange method shown earlier.

If the index set is larger than the number of elements in the collection, an exception of type `ArgumentOutOfRangeException` is thrown.

## Accessing Elements

All classes that implement the `IList` and `IList<T>` interface offer an indexer, so you can access the elements by using an indexer and passing the item number. The first item can be accessed with an index value 0. By specifying `racers[3]`, for example, you access the fourth element of the list:

```
Racer r1 = racers[3];
```

When you use the `Count` property to get the number of elements, you can do a for loop to iterate through every item in the collection, and you can use the indexer to access every item (code file `ListSamples/Program.cs`):

```
for (int i = 0; i < racers.Count; i++)
{
    Console.WriteLine(racers[i]);
}
```

> NOTE Indexed access to collection classes is available with `ArrayList`, `StringCollection`, and `List<T>`.

Because `List<T>` implements the interface `IEnumerable`, you can iterate through the items in the collection using the `foreach` statement as well (code file `ListSamples/Program.cs`):

```
foreach (var r in racers)
{
    Console.WriteLine(r);
}
```

> NOTE Chapter 7 explains how the `foreach` statement is resolved by the compiler to make use of the `IEnumerable` and `IEnumerator` interfaces.

## Removing Elements

You can remove elements by index or pass the item that should be removed. Here, the fourth element is removed from the collection:

```
racers.RemoveAt(3);
```

You can also directly pass a `Racer` object to the `Remove` method to remove this element. Removing by index is faster, because here the collection must be searched for the item to remove. The `Remove` method first searches in the collection to get the index of the item with the `IndexOf` method and then uses the index to remove the item. `IndexOf` first checks whether the item type implements the interface `IEquatable<T>`. If

