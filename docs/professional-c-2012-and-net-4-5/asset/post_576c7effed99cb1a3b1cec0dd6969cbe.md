
on first name. The Take extension method that is added to the result of the LINQ query is used to return the first 10 results:

```
var racers = (from r in Formula1.GetChampions()
 orderby r.Country, r.LastName, r.FirstName
 select r).Take(10);
```

The sorted result is shown here:

- Argentina: Fangio, Juan Manuel
- Australia: Brabham, Jack
- Austria: Lauda, Niki
- Austria: Lauda, Niki
- Austria: Rindt, Jochen
- Brazil: Fittipaldi, Emerson
- Brazil: Piquet, Nelson
- Brazil: Senna, Ayrton
- Canada: Villeneuve, Jacques
- Finland: Häkkinen, Mika

Doing the same with extension methods makes use of the OrderBy and ThenBy methods:

```
var racers = Formula1.GetChampions().
 OrderBy(r => r.Country).
 ThenBy(r => r.LastName).
 ThenBy(r => r.FirstName).
 Take(10);
```

## Grouping

To group query results based on a key value, the group clause can be used. Now the Formula-1 champions should be grouped by country, and the number of champions within a country should be listed. The clause group r by r.Country into g groups all the racers based on the Country property and defines a new identifier g that can be used later to access the group result information. The result from the group clause is ordered based on the extension method Count: that is applied on the group result; and if the count is the same, the ordering is done based on the key. This is because this country was the key used for grouping. The where clause filters the results based on groups that have at least two items, and the select clause creates an anonymous type with the Country and Count properties (code file EnumerableSample/Program.cs):

```
var countries = from r in Formula1.GetChampions()
 group r by r.Country into g
 where g.Count() >= 2
 select new {
 Country = g.Key,
 Count = g.Count()
 };
```

```
foreach (var item in countries)
 {
 Console.WriteLine("{0, -10} {1}", item.Country, item.Count);
 }
```

The result displays the collection of objects with the Country and Count properties:

- UK 10
- Brazil 3
- Finland 3
- Australia 2
- Austria 2
- Germany 2
- Italy 2
- USA 2

Doing the same with extension methods, the groupby clause is resolved to the GroupBy method. What's interesting with the declaration of the GroupBy method is that it returns an enumeration of objects implementing the IGrouping interface. The IGrouping interface defines the key property, so you can access the key of the group after defining the call to this method:

```
public static IEnumerable<IGrouping<TKey, TSource>> GroupBy<TSource, TKey>(
 this IEnumerable<TSource> source, Func<TSource, TKey> keySelector);
```

The group r by r.Country into g clause is resolved to GroupBy(r => r.Country) and returns the group sequence. The group sequence is first ordered by the OrderByDescending method, then by the ThenBy method. Next, the where and Select methods that you already know are invoked:

```
var countries = Formula1.GetChampions()
.GroupBy(r => r.Country)
.OrderByDescending(g => g.Count())
.ThenBy(g => g.Key)
.Where(g => g.Count() >= 2)
.Select(g => new {
Country = g.Key,
Count = g.Count()
});
```

## Grouping with Nested Objects

If the grouped objects contain nested sequences, you can do that by changing the anonymous type created by the select clause. With this example, the returned countries should contain not only the properties for the name of the country and the number of racers, but also a sequence of the names of the racers. This sequence is assigned by using an inner from/in clause assigned to the Racers property. The inner from clause is using the g group to get all racers from the group, order them by last name, and create a new string based on the first and last name (code file EnumerableSample/Program.cs):

```
var countries = from r in Formula1.GetChampions()
group r by r.Country into g
orderby g.Count() descending, g.Key
where g.Count() > 2
select new
{
Country = g.Key,
Count = g.Count(),
Racers = from ri in g
orderby ri.LastName
select ri.FirstName + " " + ri.LastName
};
foreach (var item in countries)
{
Console.WriteLine("{0, -10} {1}", item.Country, item.Count);
foreach (var name in item.Racers)
{
Console.WriteLine(" {0}", name);
}
Console.WriteLine();
}
```

The output now lists all champions from the specified countries:

UK 10
Jenson Button; Jim Clark; Lewis Hamilton; Mike Hawthorn; Graham Hill;
Damon Hill; James Hunt; Nigel Mansell; Jackie Stewart; John Surtees;
Brazil 3
Emerson Fittipaldi; Nelson Piquet; Ayrton Senna;
Finland 3
Mike Hakkinen; Kimi Raikkonen; Keke Rosberg;
Austria 2
Jack Brabham; Alan Jones;
Australia 2
Niki Lauda; Jochen Rindt;
Germany 2
Michael Schumacher; Sebastian Vettel;
Italy 2
Alberto Ascari; Nino Farina;
USA 2
Mario Andretti; Phil Hill;

## Inner Join

You can use the join clause to combine two sources based on specific criteria. First, however, let’s get
two lists that should be joined. With Formula-1, there are drivers and a constructors championships. The
drivers are returned from the method GetChampions, and the constructors are returned from the method
GetConstructorChampions. It would be interesting to get a list by year in which every year lists the driver
and the constructor champions.

To do this, the first two queries for the racers and the teams are defined (code file EnumerableSample/
Program.cs):

```
var racers = from r in Formula1.GetChampions()
from y in r.Years
select new
{
Year = y,
Name = r.FirstName + " " + r.LastName
};
var teams = from t in Formula1.GetConstructorChampions()
from y in t.Years
select new
{
Year = y,
Name = t.Team
};
```

Using these two queries, a join is done based on the year of the driver champion and the year of the team
champion with the join clause. The select clause defines a new anonymous type containing Year, Racer,
and Team properties:

```
var racersAndTeams = from r in racers
join t in teams on r.Year equals t.Year
select new
{
Year,
Champion = r.Name,
Constructor = t.Name
};
```

```
Console.WriteLine("Year World Champion\t Constructor Title");
foreach (var item in racersAndTeams)
{
    Console.WriteLine("{0}: {1,-20} {2}", item.Year, item.Champion,
        item.Constructor);
}
```

Of course you can also combine this to just one LINQ query, but that's a matter of taste:

```
var racersAndTeams =
    from r in
    (from r1 in Formula1.GetChampions()
     from yr in r1.Years
     select new
     {
         Year = yr,
         Name = r1.FirstName + " " + r1.LastName
     })
    join t in
    (from t1 in Formula1.GetConstructorChampions()
     select new
     {
         Year = yt,
         Name = t1.Name
     })
    on r.Year equals t.Year
    orderby t.Year
    select new
    {
        Year = r.Year,
        Racer = r.Name,
        Team = t.Name
    }).ToList();
```

The output displays data from the anonymous type for the first 10 years in which both a drivers and constructor championship took place:

| Year | World Champion | Constructor Title |
| :--- | :--- | :--- |
| 1958 | Mike Hawthorn | Vanwall |
| 1959 | Jack Brabham | Cooper |
| 1960 | Jack Brabham | Cooper |
| 1961 | Phil Hill | Ferrari |
| 1962 | Graham Hill | BRM |
| 1963 | Jim Clark | Lotus |
| 1964 | John Surtees | Ferrari |
| 1965 | Jim Clark | Lotus |
| 1966 | Jack Brabham | Brabham |
| 1967 | Denny Hulme | Brabham |

## Left Outer Join

The output from the previous join sample started with the year 1958 — the first year when both the drivers' and constructor championship started. The drivers' championship started earlier, in the year 1950. With an inner join, results are returned only when matching records are found. To get a result with all the years included, a left outer join can be used. A left outer join returns all the elements in the left sequence even when no match is found in the right sequence.

The earlier LINQ query is changed to a left outer join. A left outer join is defined with the join clause together with the DefaultIfEmpty method. If the left side of the query (the racers) does not have a
