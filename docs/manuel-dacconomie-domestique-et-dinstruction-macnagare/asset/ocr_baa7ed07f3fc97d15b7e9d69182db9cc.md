```
CREATE NONCLUSTERED COLUMNSTORE INDEX [IX_CS_FactProductInventory]
ON dbo.FactProductInventory
(ProductKey, DateKey, UnitCost, UnitsIn, UnitsOut, UnitsBalance)
GO
```

After adding the columnstore index and rerunning the same query, the execution statistics are significantly faster:

```
(93744 row(s) affected)
SQL Server Execution Times:
CPU time = 1015 ms, elapsed time = 1730 ms.
```

By examining the query plan shown in Figure 10-3, you see that it used a columnstore index scan in batch mode. It can also run in row mode; however, this is slower and reduces many of the performance benefits the columnstore index brings.

![](bbox=[0.13, 0.3, 0.6, 0.63])

# FIGURE 10-3 A columnstore index scan run in batch mode

Although this shows as a parallel operation, this example uses only one thread to execute 2,050 batches. Similar queries against a larger dataset would use multiple threads. A columnstore index is segmented into approximately 1 million rows, internal metadata exists to track the minimum and maximum value for the segments, and segment elimination is also used when necessary.

> **NOTE COLUMNSTORE INDEX LIMITATIONS**
>
> Columnstore indexes have limitations. Many of the initial limitations might be removed in subsequent releases. Currently:
>
> - The following data types are not permitted in a columnstore index: text, ntext, image, varchar(max), nvarchar(max), rowversion, binary, varbinary, sql_variant, uniqueidentifier, spatial, xml,