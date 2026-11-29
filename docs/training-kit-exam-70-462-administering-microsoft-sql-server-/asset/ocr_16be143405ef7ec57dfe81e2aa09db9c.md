# # Columnstore Indexes

SQL Server 2012 introduces a non-B-Tree type index: columnstore. The columnstore index is based on the VertiPaq engine technology that is used by PowerPivot. The columnstore indexes have been added to provide performance improvements for the typical data warehouse-type queries that perform aggregations over large data sets. Those queries often take minutes or hours to process by using traditional indexes. Online transaction processing (OLAP) cubes are commonly used to provide the performance levels required by businesses.

Data warehouse-type queries often use only a few of a table's columns for each query. Performance can be improved by using column-based index structures instead of the row-based indexes in these scenarios.

Because columnstore indexes organize data by columns rather than by rows, SQL Server can optimize storage by compressing repeating data values. This higher level of compression, which is approximately double the compression rate of PAGE compression, makes this index type a very effective indexing tool.

The following T-SQL sample is a typical example of a data warehouse query that can benefit from the addition of a columnstore index on its fact table. Often, these data warehouse queries contain multiple aggregations (AVG and SUM), GROUP BY for multiple columns, and sorting by using the ORDER BY clause.

```
```sql
T-SQL
USE [AdventureWorksDW2012]
GO
SET STATISTICS TIME ON
SELECT Dp.EnglishProductName, Dd.WeekNumberOfYear, Dd.CalendarYear,
AVG(Fpi.UnitCost), SUM(Fpi.UnitsOut)
FROM dbo.FactProductInventory as fpi
INNER JOIN dbo.DimProduct as Dp ON fpi.ProductKey = dp.ProductKey
INNER JOIN dbo.DimDate as Dd ON fpi.DateKey = Dd.DateKey
WHERE Dd.CalendarYear >= 2000
GROUP BY Dp.EnglishProductName, Dd.WeekNumberOfYear, Dd.CalendarYear
ORDER BY Dp.EnglishProductName, Dd.CalendarYear, Dd.WeekNumberOfYear
SET STATISTICS TIME OFF
```
```

Take a note of the time taken (Messages tab); it will look something like this:

(93744 row(s) affected)
SQL Server Execution Times:
CPU time = 5870 ms, elapsed time = 4525 ms.

The following script adds to the sample database AdventureWorksDW2012 the following columnstore index. This further demonstrates the performance benefits the columnstore index can provide:

```
```sql
T-SQL
USE [AdventureWorksDW2012]
GO
```
```