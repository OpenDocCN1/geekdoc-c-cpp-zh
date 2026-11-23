
```
Console.ReadLine()
    End Sub
End Module
```

*Code snippet from LinqTransactions project*

In this case, the `TransactionScope` object is used within a `Using` clause. This means that everything contained within that clause will happen as a single transaction; if one of the operations on the database fails, everything will be rolled back to the original state. Within this transaction, two records are submitted. The actual changes will not happen until the call to `SubmitChanges`.

## Other Methods and Properties of the DataContext Object

In addition to the items just described, several other methods and properties are available from the `DataContext` object. Table 10-4 shows some of the available methods from `DataContext`.

**TABLE 10-4: Partial List of DataContext Methods**

| METHOD | DESCRIPTION |
|---|---|
| CreateDatabase | Enables you to create a database on the server |
| DatabaseExists | Enables you to determine whether a database exists and can be opened |
| DeleteDatabase | Deletes the associated database |
| ExecuteCommand | Enables you to pass in a command to the database to be executed |
| ExecuteQuery | Enables you to pass queries directly to the database |
| GetChangeSet | The `DataContext` object keeps track of changes occurring in the database on your behalf. This method enables you to access those changes. |
| GetCommand | Provides access to the commands that are performed |
| GetTable | Provides access to a collection of tables from the database |
| Refresh | Enables you to refresh your objects from the data stored within the database |
| SubmitChanges | Executes the `INSERT`, `UPDATE`, and `DELETE` commands that have been established in your code |
| Translate | Converts an `IDataReader` to objects |

In addition to these methods, the `DataContext` object exposes some of the properties shown in Table 10-5.

**TABLE 10-5: Partial List of DataContext Properties**

| PROPERTY | DESCRIPTION |
|---|---|
| ChangeConflicts | Provides a collection of objects that caused currency conflicts when the `SubmitChanges` method was called |
| CommandTimeout | Enables you to set the timeout period for commands against the database. You should set this to a higher value if your query needs more time to execute. |
| Connection | Enables you to work with the `System.Data.SqlClient.SqlConnection` object used by the client |
| DeferredLoadingEnabled | Enables you to specify whether or not to delay the loading of one-to-many or one-to-one relationships |
| LoadOptions | Enables you to specify or retrieve the value of the `DataLoadOptions` object |
| Log | Enables you to specify the output location of the command that was used in the query |
| Mapping | Provides the metamodel on which the mapping is based. That is, this defines how the tables will be translated to VB classes. |
| ObjectTrackingEnabled | Specifies whether or not to track changes to the objects within the database for transactional purposes. If you are dealing with a read-only database, then you should set this property to false. |
| Transaction | Enables you to specify the local transaction used with the database |

## The Table(TEntity) Object

The Table(TEntity) object is a representation of the tables that you are working with from the database. For instance, you saw the use of the Product class, which is a Table(Of Product) instance. As you will see throughout this chapter, several methods are available from the Table(TEntity) object. Some of these methods are defined in Table 10-6.

| METHOD | DESCRIPTION |
|---|---|
| Attach | Enables you to attach an entity to the DataContext instance |
| AttachAll | Enables you to attach a collection of entities to the DataContext instance |
| DeleteAllOnSubmit (TSubEntity) | Enables you to put all the pending actions into a state of readiness for deletion. Everything here is enacted when the SubmitChanges method is called off of the DataContext object. |
| DeleteOnSubmit | Enables you to put a pending action into a state of readiness for deletion. Everything here is enacted when the SubmitChanges method is called off of the DataContext object. |
| GetModifiedMembers | Provides an array of modified objects. You will be able to access their current and changed values. |
| GetNewBindingList | Provides a new list for binding to the data store |
| GetOriginalEntityState | Provides an instance of the object as it appeared in its original state |
| InsertAllOnSubmit (TSubEntity) | Enables you to put all the pending actions into a state of readiness for insertion. Everything here is enacted when the SubmitChanges method is called off of the DataContext object. |
| InsertOnSubmit | Enables you to put a pending action into a state of readiness for insertion. Everything here is enacted when the SubmitChanges method is called off of the DataContext object. |

## QUERYING THE DATABASE

As you have seen so far in this chapter, there are a number of ways in which you can query the database from the code of your application. In some of the simplest forms, your queries looked like the following:

```
Dim query As Table(Of title) = dc.titles
```

This command retrieved the entire Titles table to your Query object instance.

## Using Query Expressions

In addition to pulling down a straight table using dc.Titles, you are about to use a strongly typed query expression directly in your code:

```
Sub SimpleSelect()
    Dim dc As New PubsDataContext
    Dim query As IQueryable(Of Title)
    query = From p In dc.Titles Select p
    For Each item In query
        Console.WriteLine(item.title_id & " : " & item.title)
    Next
End Sub
```

*Code snippet from LinqExpressions project*

In this case, a Query object (again, a Table(Of title) object) is populated with the query value of From p in dc.Titles Select p.

## Query Expressions in Detail

You can use several query expressions from your code. The preceding example is a simple select statement that returns the entire table. Table 10-7 shows some of the other query expressions that you have at your disposal.

| EXPRESSION TYPE | DESCRIPTION |
|---|---|
| Project | Select <expression> |
| Filter | Where <expression>, Distinct |
| Test | Any<<expression>>, All<<expression>> |
| Join | <expression> Join <expression> On <expression> Equals <expression> |
| Group | Group By <expression>, Into <expression>, <expression> Group Join <decision> On <expression> Equals <expression> Into <expression> |
| Aggregate | Count<<expression>>, Sum<<expression>>, Min<<expression>>, Max<<expression>>, Avg<<expression>>> |
| Partition | Skip (While) <expression>, Take (While) <expression> |
| Set | Union, Intersect, Except |
| Order | Order By <expression>, <expression>[Ascending | Descending] |

## Filtering Using Expressions

In addition to straight queries for the entire table, you can filter items using the Where and Distinct options. The following example queries the Products table for a specific type of record:

```
Dim query = From p In dc.Titles
    Where p.title.StartsWith("S")
    Select p
```

Here, this query is selecting all the records from the Titles table that start with the letter “S.” This is done via the Where p.title.StartsWith("S") expression. You will find a large selection of methods available off the ProductName property that enable you to fine-tune the filtering you need.

You can add as many of these expressions to the list as you need. For instance, the next example adds two Where statements to your query:

```
Dim query = From p In dc.Titles
    Where p.title.StartsWith("S")
```

In this case, a filter expression looks for items with a product name starting with the letter “S,” and then a second expression is included to ensure that a second criterion is also applied, which states that the items must also end with a question mark.

## Performing Joins

In addition to working with one table, you can work with multiple tables and perform joins with your queries. If you add the sale, store and title tables onto the pubs.diagram design surface, you will get the result shown in Figure 10-9.

After you drag and drop these elements onto the design surface, Visual Studio knows that there is a relationship between them and it creates the relationship for you in the code, represented by the black arrow.

From here, you can use a Join statement in your query to work with these tables, as shown in the following example:

![](img/855329d412afe94041d9d66af91073f1_473_0.png)

```vb
Module Main
    Sub Main()
        Dim dc As New PubsDataContext
        ' display the generated SQL in the console
        dc.Log = Console.Out
        ' returned data includes only three properties
        ' from different tables
        Dim query = From t In dc.titles
                    Join s In dc.sales
                    On s.title_id Equals t.title_id
                    Join st In dc.stores
                    On st.stor_id Equals s.stor_id
                    Order By st.stor_id
                    Select st.stor_name, t.title, s.qty
        For Each item In query
            Console.WriteLine("{0} sold {1} copies of '{2}'.",
                item.stor_name,
                item.qty,
                item.title)
        Next
        Console.WriteLine("Press ENTER to exit")
        Console.ReadLine()
    End Sub
End Module
```

This example is pulling from the three tables and joining on the key columns in those tables. The DataContext’s log is redirected to the console to enable you to see the generated SQL statement:

```sql
SELECT [t2].[stor_name], [t0].[title], [t1].[qty]
FROM [dbo].[titles] AS [t0]
```
