```
var stringList = new List<string>();
stringList.Add("one");
stringList.Add("two");
```

The variable `racers` is defined as type `List<Racer>`. With the `new` operator, a new object of the same type is created. Because the class `List<T>` was instantiated with the concrete class `Racer`, now only `Racer` objects can be added with the `Add` method. In the following sample code, five `Formula-1` racers are created and added to the collection. The first three are added using the collection initializer, and the last two are added by invoking the `Add` method explicitly (code file `ListSamples/Program.cs`):

```
var graham = new Racer(7, "Graham", "Hill", "UK", 14);
var emerson = new Racer(13, "Emerson", "Fittipaldi", "Brasil", 14);
var mario = new Racer(16, "Mario", "Andretti", "USA", 12);
var racers = new List<Racer>(20) { graham, emerson, mario };
racers.Add(new Racer(24, "Michael", "Schumacher", "Germany", 91));
racers.Add(new Racer(27, "Mika", "Hakkinen", "Finland", 20));
```

With the `AddRange` method of the `List<T>` class, you can add multiple elements to the collection at once. The method `AddRange` accepts an object of type `IEnumerable<T>`, so you can also pass an array as shown here:

```
racers.AddRange(new Racer[] {
    new Racer(14, "Niki", "Lauda", "Austria", 25),
    new Racer(21, "Alain", "Prost", "France", 51)});
```

> NOTE The collection initializer can be used only during declaration of the collection. The AddRange method can be invoked after the collection is initialized.

If you know some elements to the collection when instantiating the list, you can also pass any object that implements `IEnumerable<T>` to the constructor of the class. This is very similar to the `AddRange` method:

```
var racers = new List<Racer>{
new Racer[]{
new Racer(12, "Jochen", "Rindt", "Austria", 6),
new Racer(22, "Myron", "Senna", "Brasil", 41)});
```

# Inserting Elements

You can insert elements at a specified position with the `Insert` method:

```
racers.Insert(3, new Racer(6, "Phil", "Hill", "USA", 3));
```

The method `InsertRange` offers the capability to insert a number of elements, similar to the `AddRange` method shown earlier.

If the index set is larger than the number of elements in the collection, an exception of type `ArgumentOutOfRangeException` is thrown.

# Accessing Elements

All classes that implement the `IList` and `IList<T>` interface offer an indexer, so you can access the elements by using an indexer and passing the item number. The first item can be accessed with an index value 0. By specifying `racers[3]`, for example, you access the fourth element of the list: