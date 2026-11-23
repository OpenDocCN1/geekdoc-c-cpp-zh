```
join t in
    from in
    from yt in tl.GetConstructorChampions()
    where yt > year
    select new
    {
        Year = yt,
        Name = tl.Name
    }
on r.Year equals t.Year
select new
{
    Year = r.Year,
    Racer = r.Name,
    Team = t.Name
};
```

The output displays data from the anonymous type:

| Year | Champion | Constructor | Constructor Title |
|---|---|---|---|
| 2004 | Michael Schumacher | Ferrari | |
| 2005 | Fernando Alonso | Renault | |
| 2006 | Fernando Alonso | Renault | |
| 2007 | Kimi Räikkönen | Ferrari | |
| 2008 | Lewis Hamilton | Ferrari | |

# Set Operations

The extension methods Distinct(), Union(), Intersect(), and Except() are set operations. Let's create a sequence of Formula-1 champions driving a Ferrari and another sequence of Formula-1 champions driving a McLaren, and then let's find out if any driver has been a champion driving both of these cars. Of course, that's where the Intersect() extension method can help.

First get all champions driving a Ferrari. This is just using a simple LINQ query with a compound from to access the property Cars that's returning a sequence of string objects:

```
var ferrariDrivers = from f in
    Formula1.GetChampions()
    from c in r.Cars
    where c == "Ferrari"
    orderby r.LastName
    select r;
```

code snippet EnumerableSample/Program.cs

Now the same query with a different parameter of the where clause would be needed to get all McLaren racers. It's not a good idea to write the same query another time. You have one option to create a method where you can pass the parameter car:

```
private static IEnumerable<Racer> GetRacersByCar(string car)
{
    return from r in Formula1.GetChampions()
    where c == car
    orderby r.LastName
    select r;
}
```

However, because the method wouldn't be needed in other places, defining a variable of a delegate type to hold the LINQ query is a good approach. The variable racersByCar needs to be of a delegate type that