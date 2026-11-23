NOTE The Dictionary<TKey, TValue> class supports only a single value for a key. With the class Lookup<TKey, TElement> from the namespace System.Linq, you can have multiple values for a single key. These classes are covered in detail in Chapter 10, “Collections.”

Using the compound from query, the sequence of racers and cars is flattened, and an anonymous type with the properties Car and racer is created. With the lookup that is returned, the key should be of type string referencing the car, and the value should be of type Racer. To make this selection, you can pass a key and an element selector to one overload of the ToLookup method. The key selector references the Car property, and the element selector references the Racer property:

```
var racers = from r in Formula1.GetChampions()
             from c in r.Cars
             select new
             {
                 Car = c,
                 Racer = r
             }).ToLookup(car => car.Car, car => car.Racer);

if (racers.Contains("Williams"))
{
    foreach (var williamsRacer in racers["Williams"])
    {
        Console.WriteLine(williamsRacer);
    }
}
```

The result of all “Williams” champions accessed using the indexer of the Lookup class is shown here:

Alan Jones
Keke Rosberg
Nigel Mansell
Alain Prost
Damon Hill
Jacques Villeneuve

In case you need to use a LINQ query over an untyped collection, such as the ArrayList, you can use the Cast method. In the following example, an ArrayList collection that is based on the Object type is filled with Racer objects. To make it possible to define a strongly typed query, you can use the Cast method:

```
var list = new System.Collections.ArrayList(Formula1.GetChampions())
           as System.Collections.ICollection;

var query = from r in list.Cast<Racer>()
            where r.Country == "USA"
            orderby r.Wins descending
            select r;

foreach (var racer in query)
{
    Console.WriteLine("{0:D}", racer);
}
```

# Generation Operators

The generation operators Range, Empty, and Repeat are not extension methods, but normal static methods that return sequences. With LINQ to Objects, these methods are available with the Enumerable class.