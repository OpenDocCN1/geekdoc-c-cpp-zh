
names.Add("John");
names.Add("Juan");
names.Add("Mike");
names.Add("Denny");
Console.WriteLine("Second iteration");
foreach (string name in namesWithJ)
{
    Console.WriteLine(name);
}

Because the iteration does not happen when the query is defined, but does happen with every foreach, changes can be seen, as the output from the application demonstrates:

```
First iteration
Juan
Second iteration
Jack
Jim
John
Juan
```

Of course, you also must be aware that the extension methods are invoked every time the query is used within an iteration. Most of the time this is very practical, because you can detect changes in the source data. However, sometimes this is impractical. You can change this behavior by invoking the extension methods ToList, ToArray, and the like. In the following example, you can see that ToList iterates through the collection immediately and returns a collection implementing List<string>. The returned list is then iterated through twice; in between iterations, the data source gets new names:

```
var names = new List<string> { "Mino", "Alberto", "Juan", "Mike", "Phil" };
var namesWithJ = (from n in names
where n.StartsWith("J")
orderby n
select n).ToList();
Console.WriteLine("First iteration");
foreach (string name in namesWithJ)
{
    Console.WriteLine(name);
}
Console.WriteLine();
```

```
names.Add("John");
names.Add("Jule");
names.Add("Jack");
names.Add("Denny");
Console.WriteLine("Second iteration");
foreach (string name in namesWithJ)
{
    Console.WriteLine(name);
}
```

The result indicates that in between the iterations the output stays the same although the collection values have changed:

```
First iteration
Juan
Second iteration
Juan
```

## STANDARD QUERY OPERATORS

Where, OrderByDescending, and Select are only a few of the query operators defined by LINQ. The LINQ query defines a declarative syntax for the most common operators. There are many more query operators available with the Enumerable class.

The following table lists the standard query operators defined by the Enumerable class.

| STANDARD QUERY OPERATORS | DESCRIPTION |
| :--- | :--- |
| Where OfType<TResult> | Filtering operators define a restriction to the elements returned. With the Where query operator you can use a predicate, for example, a Lambda expression that returns a bool. OfType<TResult> filters the elements based on the type and returns only the elements of the type TResult. |
| Select SelectMany | Projection operators are used to transform an object into a new object of a different type. Select and SelectMany define a projection to select values of the result based on a selector function. |
| OrderBy ThenBy OrderByDescending ThenByDescending Reverse | Sorting operators change the order of elements returned. OrderBy sorts values in ascending order, OrderByDescending sorts values in descending order. ThenBy and ThenByDescending operators are used for a secondary sort if the first sort gives similar results. Reverse reverses the elements in the collection. |
| Join GroupJoin | Join operators are used to combine collections that might not be directly related to each other. With the Join operator a join of two collections based on key selector functions can be done. This is like the JOIN you know from SQL. The GroupJoin operator joins two collections and groups the results. |
| GroupBy ToLookup | Grouping operators put the data into groups. The GroupBy operator groups elements with a common key. ToLookup groups the elements by creating a one-to-many dictionary. |
| Any All Contains | Quantifier operators return a Boolean value if elements of the sequence satisfy a specific condition. Any, All, and Contains are quantifier operators. Any determines whether any element in the collection satisfies a predicate function; All determines whether all elements in the collection satisfy a predicate. Contains checks whether a specific element is in the collection. |
| Take Skip TakeWhile SkipWhile | Partitioning operators return a subset of the collection. Take, Skip, TakeWhile, and SkipWhile are partitioning operators. With these, you get a partial result. With Take, you have to specify the number of elements to take from the collection; Skip ignores the specified number of elements and takes the rest. TakeWhile takes the elements as long as a condition is true. SkipWhile skips the elements if the condition is true. |
| Distinct Union Intersect Except Zip | Set operators return a collection set. Distinct removes duplicates from a collection. With the exception of Distinct, the other set operators require two collections. Union returns unique elements that appear in either of the two collections. Intersect returns elements that appear in both collections. Except returns elements that appear in just one collection. Zip combines two collections into one. |
| First | Element operators return just one element. First returns the first element that satisfies a condition. FirstOrDefault is like First, but it returns a default value of the type if the element is not found. Last returns the last element that satisfies a condition. With ElementAt, you specify the position of the element to return. Single returns only the one element that satisfies a condition. If more than one element satisfies the condition, an exception is thrown. All the XXOrDefault methods are like the methods that start with the same prefix, but they return the default value of the type if the element is not found. |
| FirstOrDefault | |
| Last | |
| LastOrDefault | |
| ElementAt | |
| ElementAtOrDefault | |
| Single | |
| SingleOrDefault | |
| Count | Aggregate operators compute a single value from a collection. With aggregate operators, you can get the sum of all values, the number of all elements, the element with the lowest or highest value, an average number, and so on. |
| Sum | |
| Min | |
| Max | |
| Average | |
| Aggregate | |
| ToArray | Conversion operators convert the collection to an array: IEnumerable, IList, IDictionary, and so on. The Cast method casts every item of the collection to the generic argument type. |
| AsEnumerable | |
| ToList | |
| ToDictionary | |
| Cast<TResult> | |
| Empty | Generation operators return a new sequence. The collection is empty using the Empty operator; Range returns a sequence of numbers, and Repeat returns a collection with one repeated value. |
| Range | |
| Repeat | |

The following sections provide examples demonstrating how to use these operators.

### Filtering

This section looks at some examples for a query. The sample application is a console application making use of these namespaces:

- System
- System.Collections.Generic
- System.Linq

This sample application available with the code download offers passing command-line arguments for every different feature shown. In the Debug section in the Properties page, you can configure the command-line arguments as needed to run the different sections of the application. Using the command line, you can invoke the commands using the .NET Core command-line utility in this way:

```
dotnet run -- -f
```

which passes the argument -f to the application.

With the where clause, you can combine multiple expressions—for example, get only the racers from Brazil and Austria who won more than 15 races. The result type of the expression passed to the where clause just needs to be of type bool (code file EnumerableSample/FilteringSamples.cs):

```csharp
static void Filtering()
{
    var racers = from r in Formula1.GetChampions()
                 where r.Wins > 15 &&
                 (r.Country == "Brazil" || r.Country == "Austria")
                 select r;

    foreach (var r in racers)
    {
        Console.WriteLine($"{r:A}");
    }
}
```

Starting the program with this LINQ query returns Niki Lauda, Nelson Piquet, and Ayrton Senna, as shown here:

- Niki Lauda, Austria, Starts: 173, Wins: 25
- Nelson Piquet, Brazil, Starts: 204, Wins: 23
- Ayrton Senna, Brazil, Starts: 161, Wins: 41

Not all queries can be done with the LINQ query syntax, and not all extension methods are mapped to LINQ query clauses. Advanced queries require using extension methods. To better understand complex queries with extension methods, it’s good to see how simple queries are mapped. Using the extension methods Where and Select produces a query very similar to the LINQ query done before (code file EnumerableSample/FilteringSamples.cs):

```csharp
static void FilteringWithMethods()
{
    var racers = Formula1.GetChampions()
        .Where(r => r.Wins > 15 &&
        (r.Country == "Brazil" || r.Country == "Austria"))
        .Select(r => r);
    //...
}
```

### Filtering with Index

One scenario in which you can’t use the LINQ query is an overload of the Where method. With an overload of the Where method, you can pass a second parameter that is the index. The index is a counter for every result returned from the filter. You can use the index within the expression to do some calculation based on the index. In the following example, the index is used within the code that is called by the Where extension method to return only racers whose last name starts with A if the index is even (code file EnumerableSample/FilteringSamples.cs):

```csharp
static void FilteringWithIndex()
{
    var racers = Formula1.GetChampions()
        .Where((r, index) => r.LastName.StartsWith("A") && index % 2 == 0);
    foreach (var r in racers)
    {
        Console.WriteLine($"{r:A}");
    }
}
```
