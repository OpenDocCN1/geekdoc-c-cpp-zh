used. This interface defines the properties CanChangeLiveFiltering, CanChangeLiveGrouping, and canChangeLiveSorting to check the data source if these live shaping features are available. The properties IsLiveFiltering, IsLiveGrouping, and IsLiveSorting enable turning on the live shaping features—if available. With LiveFilteringProperties, LiveGroupingProperties, and LiveSortingProperties, you can define the properties of the source that should be used for live filtering, grouping, and sorting.

The sample application shows how the results of a Formula 1 race—this time the race from Barcelona in 2012—change lap by lap.

A racer is represented by the Racer class. This type has the simple properties Name, Team, and Number. These properties are implemented using auto properties, as the values of this type don't change when the application is run (code file LiveShaping/Racer.cs):

```
```csharp
public class Racer
{
   public string Name { get; set; }
   public int Number { get; set; }
   public override string ToString()
   {
      return Name;
   }
}
```
```

The class Formula1 returns a list of all racers who competed at the Barcelona race 2012 (code file LiveShaping/Formula1.cs):

```
```csharp
public class Formula1
{
   private List<Racer> racers;
   public IEnumerable<Racer> Racers
   get
   {
      return racers ?? (racers = GetRacers());
   }

   private List<Racer> GetRacers()
   {
      return new List<Racer>()
      {
         new Racer ( { Name="Sebastian Vettel", Team="Red Bull Racing", Number=1 },
         new Racer ( { Name="Mark Webber", Team="Red Bull Racing", Number=2 },
         new Racer ( { Name="Jenson Button", Team="McLaren", Number=3 },
         new Racer ( { Name="Lewis Hamilton", Team="McLaren", Number=4 },
         new Racer ( { Name="Fernando Alonso", Team="Ferrari", Number=5 },
         new Racer ( { Name="Felipe Massa", Team="Ferrari", Number=6 },
         new Racer ( { Name="Michael Schumacher", Team="Mercedes", Number=7 },
         new Racer ( { Name="Nico Rosberg", Team="Mercedes", Number=8 },
         new Racer ( { Name="Kimi Raikkonen", Team="Lotus", Number=9 },
         new Racer ( { Name="Romain Grosjean", Team="Lotus", Number=10 },
         new Racer ( { Name="Paul di Resta", Team="Force India", Number=11 },
         new Racer ( { Name="Nico Hulkenberg", Team="Force India", Number=12 },
         new Racer ( { Name="Kamui Kobayashi", Team="Sauber", Number=14 },
         new Racer ( { Name="Sergio Perez", Team="Sauber", Number=15 },
         new Racer ( { Name="Daniel Ricciardo", Team="Toro Rosso", Number=16 },
         new Racer ( { Name="Jean-Eric Vergne", Team="Toro Rosso", Number=17 },
      }
   }
}
```
```