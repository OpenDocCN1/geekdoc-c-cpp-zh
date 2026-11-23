```
{
    Console.WriteLine(ex.Message);
    }
}
}
```

Running the application produces the following output:

```
Enter employee ID (x to exit)> C386
C00336: Kevin Harwick $415,261.00
Enter employee ID (x to exit)> P547
P003547: Carl Edwards $403,466.00
Enter employee ID (x to exit)> X
Press any key to continue...
```

# Lookups

Dictionary<TKey, TValue> supports only one value per key. The class Lookup<TKey, TElement>
resembles a Dictionary<TKey, TValue> but maps keys to a collection of values. This class is implemented
in the assembly System.Core and defined with the namespace System.Linq.

Lookup<TKey, TElement> cannot be created as a normal dictionary. Instead, you have to invoke the
method ToLookup, which returns a Lookup<TKey, TElement> object. The method ToLookup is an
extension method that is available with every class implementing IEnumerable<T>. In the following
example, a list of Racer objects is filled. Because List<T> implements IEnumerable<T>, the ToLookup
method can be invoked on the racers list. This method requires a delegate of type Func<TSource, TKey>
that defines the selector of the key. Here, the racers are selected based on their country by using the lambda
expression r => r.Country. The foreach loop accesses only the racers from Australia by using the indexer
(code file LookupSample/Program.cs):

```
var racers = new List<Racer>();
racers.Add(new Racer("Jacques", "Villeneuve", "Canada", 11));
racers.Add(new Racer("Alan", "Jones", "Australia", 12));
racers.Add(new Racer("Jackie", "Stewart", "United Kingdom", 27));
racers.Add(new Racer("James", "Hunt", "United Kingdom", 10));
racers.Add(new Racer("Jack", "Brabham", "Australia", 14));
var lookupRacers = racers.ToLookup(r => r.Country);
foreach (Racer r in lookupRacers["Australia"])
{
    Console.WriteLine(r);
}
```

> NOTE You can read more about extension methods in Chapter 11, “Language
> Integrated Query.” Lambda expressions are explained in Chapter 8, “Delegates,
> Lambdas, and Events.”

The output shows the racers from Australia:

+   Alan Jones
+   Jack Brabham