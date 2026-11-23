
| STANDARD QUERY OPERATORS | DESCRIPTION |
| --- | --- |
| Join GroupJoin | Join operators are used to combine collections that might not be directly related to each other. With the Join operator a join of two collections based on key selector functions can be done. This is similar to the JOIN you know from SQL. The GroupJoin operator joins two collections and groups the results. |
| GroupBy ToLookup | Grouping operators put the data into groups. The GroupBy operator groups elements with a common key. ToLookup groups the elements by creating a one-to-many dictionary. |
| Any All Contains | Quantifier operators return a Boolean value if elements of the collection exist that satisfy a condition. All determines whether all quantifier operators. Any determines if any element in the collection satisfies a predicate function; All determines if all elements in the collection satisfy a predicate. Contains checks whether a specific element is in the collection. These operators return a Boolean value. |
| Take Skip TakeWhile SkipWhile | Partitioning operators return a subset of the collection. Take, Skip, TakeWhile, and SkipWhile are partitioning operators. With these, you get a partial result. With Take, you have to specify the number of elements to take from the collection; Skip skips a specified number of elements and then takes the rest. TakeWhile and SkipWhile take elements as long as a predicate is true. |
| Distinct Union Intersect Except Zip | Set operators return a collection set. Distinct removes duplicates from a collection. With the exception of Distinct, the other set operators require two collections. Union returns unique elements that appear in either of the two collections. Intersect returns elements that appear in both collections. Except returns elements that appear in just one collection. Zip is new with .NET 4 and combines two collections into one. |
| First FirstOrDefault Last LastOrDefault ElementAt ElementAtOrDefault Single SingleOrDefault | Element operators return just one element. First returns the first element that satisfies a condition. FirstOrDefault is similar to First, but it returns a default value of the type if the element is not found. Last returns the last element that satisfies a condition. LastOrDefault returns the default value if no element satisfies a condition. Single returns only the one element that satisfies a condition. If more than one element satisfies the condition, an exception is thrown. |
| Count Sum Min Max Average Aggregate | Aggregate operators compute a single value from a collection. With aggregate operators, you can get the sum of all values, the number of all elements, the element with the lowest or highest value, an average number, and so on. |
| ToArray AsEnumerable ToList ToDictionary Cast<TResult> | Conversion operators convert the collection to an array: IEnumerable, IList, IDictionary, and so on. |
| Empty Range Repeat | Generation operators return a new sequence. The collection is empty using the Empty operator; Range returns a sequence of numbers, and Repeat returns a collection with one repeated value. |

The following sections are examples of using these operators.

## Filtering

Have a look at some examples for a query.

With the where clause, you can combine multiple expressions; for example, get only the racers from Brazil and Austria who won more than 15 races. The result type of the expression passed to the where clause just needs to be of type bool:

```csharp
var racers = from r in Formula1.GetChampions()
             where r.Wins > 15 &&
             (r.Country == "Brazil" || r.Country == "Austria")
             select r;

foreach (var r in racers)
{
    Console.WriteLine("{0:A}", r);
}
```

code snippet Enumerablesample/Program.cs

Starting the program with this LINQ query returns Niki Lauda, Nelson Piquet, and Ayrton Senna as shown:

```
Niki Lauda, Austria; Starts: 173, Wins: 25
Nelson Piquet, Brazil; Starts: 204, Wins: 23
Ayrton Senna, Brazil; Starts: 161, Wins: 41
```

Not all queries can be done with the LINQ query. Not all extension methods are mapped to LINQ query clauses. Advanced queries require using extension methods. To better understand complex queries with extension methods, it’s good to see how simple queries are mapped. Using the extension methods Where() and Select() produces a query very similar to the LINQ query done before:

```csharp
var racers = Formula1.GetChampions()
    .Where(r => r.Wins > 15 &&
    (r.Country == "Brazil" || r.Country == "Austria"))
    .Select(r => r);
```

## Filtering with Index

One example where you can’t use the LINQ query is an overload of the Where() method. With an overload of the Where() method you can pass a second parameter that is the index. The index is a counter for every result returned from the filter. You can use the index within the expression to do some calculation based on the index. Here the index is used within the code that is called by the Where() extension method to return only racers whose last name starts with A if the index is even:

```csharp
var racers = Formula1.GetChampions()
    .Where((r, index) => r.LastName.StartsWith("A") && index % 2 == 0);
foreach (var r in racers)
{
    Console.WriteLine("{0:A}", r);
}
```

All the racers with last names beginning with the letter A are Alberto Ascari, Mario Andretti, and Fernando Alonso. Because Mario Andretti is positioned within an index that is odd, he is not in the result:

```
Alberto Ascari, Italy; starts: 32, wins: 10
Fernando Alonso, Spain; starts: 132, wins: 21
```

## Type Filtering

For filtering based on a type you can use the OfType() extension method. Here the array data contains both string and int objects. Using the extension method OfType(), passing the string class to the generic parameter returns only the strings from the collection:

```csharp
object[] data = { "one", 2, 3, "four", "five", 6 };
var query = data.OfType<string>();
foreach (var s in query)
{
    Console.WriteLine(s);
}
```

Running this code, the strings one, four, and five are displayed:

- one
- four
- five

## Compound from

If you need to do a filter based on a member of the object that itself is a sequence, you can use a compound from. The Racer class defines a property Cars where Cars is a string array. For a filter of all racers who were champions with a Ferrari, you can use the LINQ query as shown. The first from clause accesses the Racer objects returned from Formula1.GetChampions(). The second from clause accesses the Cars property of the Racer class to return all cars of type string. Next the cars are used with the where clause to filter only the racers who were champions with a Ferrari:

```csharp
var ferrariDrivers = from r in Formula1.GetChampions()
from c in r.Cars
where c == "Ferrari"
orderby r.LastName
select r.FirstName + " " + r.LastName;
```

If you are curious about the result of this query, all Formula-1 champions driving a Ferrari are:

- Alberto Ascari
- Juan Manuel Fangio
- Mike Hawthorn
- Phil Hill
- Niki Lauda
- Kimi Räikkönen
- John Surtees
- Michael Schumacher
- John Surtees

The C# compiler converts a compound from clause with a LINQ query to the SelectMany() extension method. SelectMany() can be used to iterate a sequence of a sequence. The overload of the SelectMany method that is used in the example is shown here:

```csharp
public static IEnumerable<TResult> SelectMany<TSource, TCollection, TResult>(
    this IEnumerable<TSource> source,
    Func<TSource, IEnumerable<TCollection>> collectionSelector,
    Func<TSource, TCollection, TResult> resultSelector)
```

The first parameter is the implicit parameter that receives the sequence of Racer objects from the GetChampions() method. The second parameter is the collectionSelector delegate where the inner sequence is defined. With the Lambda expression r => r.Cars the collection of cars should be returned. The third parameter is a delegate that is now invoked for every car and receives the Racer and car object. The Lambda expression creates an anonymous type with a Racer and a Car property. As a result of this
