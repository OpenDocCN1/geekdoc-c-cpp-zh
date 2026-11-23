+   - Brazil 3
+     Emerson Fittipaldi; Nelson Piquet; Ayrton Senna,
+   - Finland 3
+     Mika Hakkinen; Kimi Raikkonen; Keke Rosberg;
+   - Germany 3
+     Nico Rosberg; Michael Schumacher; Sebastian Vettel;
+   - Australia 2
+     Mark Webber; Alan Jones;
+   - Austria 2
+     Niki Lauda; Jochen Rindt;
+   - Italy 2
+     Alberto Ascari; Nino Farina;
+     Mario Andretti; Phil Hill;

# Inner Join

You can use the `join` clause to combine two sources based on specific criteria. First, however, let's get two lists that should be joined. With Formula1, there are drivers and a constructor champions. The drivers are returned from the method GetChampions, and the constructors are returned from the method GetConstructorChampions. It would be interesting to get a list by year in which every year lists the driver and the constructor champions.

To do this, the first two queries for the racers and the teams are defined (code file EnumerableSample/JoinsSamples.cs):

```
static void InnerJoin()
{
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
                    Name = t.Name
                };
    // ...
}
```

Using these two queries, a join is done based on the year of the driver champion and the year of the team champion with the join clause. The select clause defines a new anonymous type containing Year, Racer, and Team properties:

```
var racersAndTeams = (from r in racers
                     join t in teams on r.Year equals t.Year
                     select new
                     {
                         r.Year,
                         Champion = r.Name,
                         Constructor = t.Name
                     }).Take(10);

Console.WriteLine("Year World Champion\tConstructor Title");
```