```
{
    Year = r.Year,
    Champion = r.Name,
    Constructor = t.Name
}).OrderBy(item => item.Year).Take(10);
} //...
```

The output displays data from the anonymous type for the first 10 years in which both a drivers' and constructor championship took place:

Year World Champion Constructor Title
1958: Mike Hawthorn Vanwall
1959: Jack Brabham Cooper
1960: Jack Brabham Cooper
1961: Phil Hill Ferrari
1962: Graham Hill BRM
1963: Jim Clark Lotus
1964: John Surtees Ferrari
1965: Jim Clark Lotus
1966: Jack Brabham Brabham
1967: Denny Hulme Brabham

![](bbox=[0.65, 0.33, 0.88, 0.43])

Figure 12-1 shows a graphical presentation of two collections combined with an inner join. Using an inner join, the results are matches with both collections.

# Left Outer Join

The output from the previous join sample started with the year 1958— the first year when both the drivers' and constructor championship started earlier, in the year 1950. With an inner join, results are returned only when matching records are found. To get a result with all the years included, you can use a left outer join. A left outer join returns all the elements in the left sequence even when no match is found in the right sequence.

The earlier LINQ query is changed to a left outer join. A left outer join is defined with the join clause together with the DefaultIfEmpty method. If the left side of the query (the racers) does not have a matching constructor champion, the default value for the right side is defined by the DefaultIfEmpty method (code file EnumerableSample/JoinSamples.cs):

```
static void LeftOuterJoin()
{
    //...
    var racersAndTeams =
    (from r in racers
    join t in teams on r.Year equals t.Year into rt
    from t in rt.DefaultIfEmpty()
    orderby r.Year
    select new
    {
    Year = r.Year,
    Champion = r.Name,
    Constructor = t == null ? "no constructor championship" : t.Name
    }).Take(10);
    //...
```

Doing the same query with the extension methods, the GroupJoin method is used. The first three parameters are similar to Join and GroupJoin. The result of groupJoin is different. Instead of a flat list that is returned from the Join method, GroupJoin returns a list where every matching item of the first list contains