The method ToTraceString shows the generated SQL statement:

```
SELECT
[Extent1].[Id] AS [Id],
[Extent1].[FirstName] AS [FirstName],
[Extent1].[LastName] AS [LastName],
[Extent1].[Nationality] AS [Nationality],
[Extent1].[Starts] AS [Starts],
[Extent1].[Wins] AS [Wins],
[Extent1].[Points] AS [Points],
[Extent1].[DateOfBirth] AS [DateOfBirth],
[Extent1].[DateOfDeath] AS [DateOfDeath],
[Extent1].[DateOfBirth] AS [DateOfBirth],
[Extent1].[DateOfDeath] AS [DateOfDeath]
FROM [dbo].[Racers] AS [Extent1]
WHERE [Extent1].[Nationality] = @Country
```

Of course, you can also specify the complete Entity SQL:

```
string country = "Brazil";
ObjectQuery<Racer> racers =
    context.CreateQuery<Racer>(
    "SELECT VALUE it FROM FormulaEntities.Racers AS it " +
    "WHERE it.Nationality = @Country",
    new ObjectParameter("Country", country));
```

The class ObjectQuery<T> offers several query builder methods, as described in the following table. Many of these methods are very similar to the LINQ extension methods covered in Chapter 11, “Language Integrated Query.” An important difference with the methods here is that instead of parameters of type delegate or expression<T>, the parameter type with ObjectQuery<T> is usually of type string.

| OBJECTQUERY<T> QUERY BUILDER METHOD | DESCRIPTION |
| :--- | :--- |
| Where | Enables you to filter the results based on a condition. |
| Distinct | Creates a query with unique results. |
| Except | Returns the result without the items that meet the condition with the except filter. |
| GroupBy | Creates a new query to group entities based on a specified criterion. |
| Include | With relations, you saw earlier that related items are delay loaded. It is required to invoke the Load method of the EntityCollection<T> class to get related entities into the object context. Instead of using the Load method, you can specify a query with the Include method to eager fetch-related entities. |
| OfType | Specifies returning only those entities of a specific type. This is very helpful with TPH relations. |
| OrderBy | Defines the sort order of the entities. |
| Select | These methods return a projection of the results. Select returns the result items in the form of a DbDataRecord. SelectValue returns the values as scalars or complex types as defined by the generic parameter TResultType. |
| SelectValue | |
| Skip | These methods are useful for paging. Skip a number of items with the Skip method, and take a specified number as defined by the Top method. |
| Top | |
| Intersect | These methods are used to combine two queries. Intersect returns a query containing only the results that are available in both of the queries. |
| Union | Union combines the queries and returns the complete result without duplicates. UnionAll also includes duplicates. |
| UnionAll | |