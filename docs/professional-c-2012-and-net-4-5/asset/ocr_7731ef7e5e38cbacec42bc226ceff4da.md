Using the OfType method offers an easy way to get the result from a specific type:

```
foreach (var p in data.Payments.OfType<CreditcardPayment>())
{
 Console.WriteLine("() (0) (2)", p.Name, p.Amount, p.CreditCard);
}
```

The T-SQL statement that's generated from this query is very efficient to filter the type with the WHERE clause because it is defined from the model:

```
SELECT
'0X0' AS [C1],
[Extent1].[Id] AS [Id],
[Extent1].[Amount] AS [Amount],
[Extent1].[Name] AS [Name],
[Extent1].[Number] AS [Number],
FROM [dbo].[Payments] AS [Extent1]
WHERE [Extent1].[Type] = 'N'CREDITCARD'
```

# Table per Type

With TPT, one table maps to one type. The Formula1 database has a schema with the tables Racers, RaceResults, Races, and Circuits. The RaceResults table has a relationship with the Racers table with the foreign key RacerId; and the Races table relates to the Circuits table with the foreign key CircuitId.

Figure 33-6 shows the entity types Racer, RaceResult, Race, and Circuit. There are several one-to-many relationships.

![](bbox=[0.14, 0.495, 0.6, 0.88])

FIGURE 33-6