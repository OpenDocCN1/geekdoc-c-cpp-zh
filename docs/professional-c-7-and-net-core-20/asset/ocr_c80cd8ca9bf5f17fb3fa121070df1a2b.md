> NOTE The set operations compare the objects by invoking the GetHashCode and Equals methods of the entity class. For custom comparisons, you can also pass an object that implements the interface IEqualityComparer<T>. In the preceding example, the GetChampions method always returns the same objects, so the default comparison works. If that's not the case, the set methods offer overloads in which a comparison can be defined.

# # Zip

The Zip method enables you to merge two related sequences into one with a predicate function.

First, two related sequences are created, both with the same filtering (country Italy) and ordering. For merging this is important, as item 1 from the first collection is merged with item 1 from the second collection, item 2 with item 2, and so on. In case the count of the two sequences is different, zip stops when the end of the smaller collection is reached.

The items in the first collection have a Name property, and the items in the second collection have LastName and Starts properties.

Using the Zip method on the collection racerNames requires the second collection racerNamesAndStarts as the first parameter. The second parameter is of type Func<TFirst, TSecond, TResult>. This parameter is implemented as a lambda expression and receives the elements of the first collection with the parameter first, and the elements of the second collection with the parameter second. The implementation creates and returns a string containing the Name property of the first element and the Starts property of the second element (code file EnumerableSample/LinqSamples.cs):

```
```csharp
static void ZipOperation()
{
    var racerNames = from r in Formula1.GetChampions()
                     where r.Country == "Italy"
                     orderby r.Wins descending
                     select new
                     {
                         Name = r.FirstName + " " + r.LastName
                     };

    var racerNamesAndStarts = from r in Formula1.GetChampions()
                              where r.Country == "Italy"
                              orderby r.Wins descending
                              select new
                              {
                                  r.LastName,
                                  r.Starts
                              };

    var racers = racerNames.Zip(racerNamesAndStarts,
        (first, second) => first.Name + " starts: " + second.Starts);

    foreach (var r in racers)
    {
        Console.WriteLine(r);
    }
}
```
```