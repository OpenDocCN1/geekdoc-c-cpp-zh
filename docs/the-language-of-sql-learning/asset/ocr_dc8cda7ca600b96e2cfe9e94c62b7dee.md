Additionally, we must manually join the two tables on the CustomerID column that appears in both tables. This is done by drawing a line to connect the columns. We also need to double-click the line to allow us to edit and specify this as an outer join between the two columns. The final step for moving this data into Excel is to select the Return Data to Microsoft Excel command under the File menu of Microsoft Query. It then shows the same Import Data options pane of Figure 20.1, allowing us to import the data into a Table, Pivot Table, or Pivot Chart. If we choose to import into a Table, the data then appears as in Figure 20.4.

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | CustomerID | FirstName | LastName | OrderID | OrderDate | OrderAmount |
| 2 | 1 Sara | Shah | 1 | 9/1/2016 | 10 |
| 3 | 2 Rumi | Shah | 2 | 9/2/2016 | 12.5 |
| 4 | 2 Rumi | Shah | 3 | 9/3/2016 | 18 |
| 5 | 3 Paul | Johnson | 4 | 9/15/2016 | 20 |
| 6 | 4 Samuel | Martinez | | | |

Figure 20.4    Excel table

We have now successfully used the Microsoft Query component of Excel to create a rudimentary query that selects data from multiple tables in a relational database and moves that data into an Excel Table. As mentioned, we can later take an additional step in Excel to create a Pivot Table from the Table. This leads us to our next topic.

# Excel Pivot Tables

Excel includes many features that overlap what can be done with SQL. For example, within Excel you can sort and filter data, and apply a myriad of transformations with numerous functions. Data can also be grouped and subtotaled. But one feature of Excel that’s difficult to replicate with SQL is the pivot table. Excel provides the ability to select any range of data on a worksheet and convert that data into a pivot table. Or, as discussed above, data can be imported from an external database into a pivot table.

At a basic level, a pivot table is the equivalent of the crosstab format that we’ve already seen. However, a key benefit of the pivot table is that it’s completely interactive and dynamic. Rather than viewing a static crosstab report, you can easily modify the pivot table by rearranging data elements into its four data areas: rows, columns, values, and filters.

To better understand the tremendous capabilities of pivot tables, let’s illustrate with an example. We’ll start with a set of data residing in an Excel worksheet. We’ll assume that the data was moved to the worksheet by utilizing a SQL statement that joined data in tables describing customers, products, and sales. The data appears in Excel as in Figure 20.5.