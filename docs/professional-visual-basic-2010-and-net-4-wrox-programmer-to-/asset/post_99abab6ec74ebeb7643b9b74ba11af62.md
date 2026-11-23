
object and then use it to access the entities in your model. The following shows a LINQ query to retrieve authors in California:

```
Sub Main()
    Dim db As New PubsEntities
    Dim authors = From a In db.Authors
                  Where a.state = "CA"
                  Order By a.au_lname, a.au_fname
                  Select a

    For Each author In authors.ToList
        Console.WriteLine("({0} {1:2}", _
            author.au_id, _
            author.au_fname, _
            author.au_lname, _
            author.phone)

    Next

    Console.WriteLine("Press ENTER to exit")
    Console.ReadLine()
End Sub
```

Code snippet from SimpleEF

Here, the new context object (PubsEntities) is defined within the routine, but you are more likely to create it once and use it throughout your application. The remainder of the query defines a restriction and a sort, and returns all the properties.

Another complaint many developers have with a tool like Entity Framework is that they don't trust an application to generate T-SQL. Unlike LINQ to SQL, Entity Framework context does not support a Log property to view the generated T-SQL. However, you can use SQL Server Profiler to view the T-SQL for this query:

```
SELECT
    [Extent1].[au_id] AS [au_id],
    [Extent1].[au_lname] AS [au_lname],
    [Extent1].[au_fname] AS [au_fname],
    [Extent1].[phone] AS [phone],
    [Extent1].[address] AS [address],
    [Extent1].[city] AS [city],
    [Extent1].[state] AS [state],
    [Extent1].[zip] AS [zip],
    [Extent1].[contract] AS [contract]
FROM [dbo].[authors] AS [Extent1]
WHERE 'CA' = [Extent1].[state]
ORDER BY [Extent1].[au_lname] ASC, [Extent1].[au_fname] ASC
```

Admittedly, this is a very simple query. However, with a slightly more complex query, you can see that the generated T-SQL is generally comparable to a hand-coded query:

```
Dim titles = From ta In Db.titleauthors
             Where ta.author.au_id = "CA"
             Order By ta.author.au_lname,
             Select New With { _
                 .Title = ta.title.au_fname,
                 .LastName = ta.author.au_lname,
                 .PublishDate = ta.title.pubdate }

For Each title In titles
    Console.WriteLine("{0} by {1} ({2:d})", _
        title.Title,
        title.FirstName,
        title.LastName,
        title.PublishDate)
```

The above query also retrieves the authors from California, but rather than returning the values from the TitleAuthors entity, it creates a new object to return. This new object returns the properties of the associated Title entity. This results in the following T-SQL (from SQL Server Profiler):

```
SELECT
    [Project1].[C1] AS [C1],
    [Project1].[title] AS [title],
    [Project1].[au_fname] AS [au_fname],
    [Project1].[au_lname] AS [au_lname],
    [Project1].[pubdate] AS [pubdate]
    FROM ( SELECT
        [Extent1].[au_lname] AS [au_lname],
        [Extent1].[au_fname] AS [au_fname],
        [Extent1].[title] AS [title],
        [Extent1].[pubdate] AS [pubdate],
        1 AS [C1]
        FROM [dbo].[titles] AS [Extent1]
        INNER JOIN [dbo].[authors] AS [Extent2]
        ON [Extent1].[au_id] = [Extent2].[au_id]
        INNER JOIN [dbo].[titles] AS [Extent3]
        ON [Extent1].[title_id] = [Extent3].[title_id]
        WHERE [Extent2].[state] = N'CA'
    )  AS [Project1]
    ORDER BY [Project1].[au_lname] ASC
```

## The ObjectContext

As you have seen from the preceding queries, you use a context object as the root of all your queries. This context is the logical equivalent of the Connection object in ADO.NET, but it does much more. The context object is a class that inherits from ObjectContext. In addition to providing access to the database, the ObjectContext is also responsible for allowing you to retrieve metadata about the entities within your model and helping the objects track their changes.

Once you have made changes to one or more objects tracked by an object context, you can apply those changes back to the database using the ObjectContext. The SaveChanges method submits the changes you have made to the database. It iterates over all the added, updated, and deleted objects and submits these changes, and returns the number of records updated.

At this point, the objects do not know that they have been saved, so you must set them back to their unchanged state. There are two ways you can do this. First, you can call the SaveChanges method with a single Boolean parameter set to SaveOptions.AcceptAllChangesAfterSave. This automatically updates the changed objects. Alternately, you can call the AcceptAllChanges method of the ObjectContext. This also iterates through all the successful updates, resetting the change tracking. The following code shows

these steps while adding and updating authors in the database:

```
' add a new author
Dim newAuthor As Author = Author.CreateAuthor(
    "555-55-5555",
    "dena",
    "White",
    "555-555-1212",
    True)
db.Authors.AddObject(newAuthor)
'update an existing author
Dim authorKey As New EntityKey("PubsEntities.Authors",
    "AuthorID", "527-72-3246")
Dim editAuthor As Author = CType(db.GetObjectByKey(authorKey), Author)
    'note: if you use this routine before renaming the
    ' properties in the model, comment this line
    'and uncomment the one below
    editAuthor.lastname = "Green"
```

before remaining properties
' editAuthor.EntityState.ToString())
Console.WriteLine("Author state after edit: {0}",
    editAuthor.EntityState.ToString())
' submit all changes setting EntityState to unchanged
Dim recs As Integer = db.SaveChanges(SaveOptions.AcceptAllChangesAfterSave)
Console.WriteLine("{0} records changed", recs)
' alternatively, you could call
db.AcceptAllChanges()
' after SubmitChanges
Console.WriteLine("Author state after save: {0}",
    editAuthor.EntityState.ToString())

Code snippet from SimpleEF

The output of this routine should be as follows:

Author state after edit: Modified
2 records changed

Author state after save: Unchanged

The update process operates within a single transaction, so if any of the changes fail, the entire SaveChanges will fail.

## MAPPING OBJECTS TO ENTITIES

Once you have completed the Entity Data Model wizard, you have a basic Entity Framework model that enables you to query your database. As you have seen, this gives you basically everything that is available with LINQ to SQL. However, you have definitely not seen all the benefits of using the Entity Framework. Exploring these benefits involves improving the conceptual model to better map to the desired structure.

### Simple Mapping

The mapping created above left you with a very thin layer over the database. Each of the generated properties were identical to the field names, and the field names in the pubs database are not exactly “friendly.” Changing these to create more “Visual Basic-like” property names is a simple matter.

Select the author table in the model and open the Mapping Details pane of Visual Studio. If it is closed, you can open it by selecting View ➤ Other Windows ➤ Entity Data Model Mapping Details.

As shown in the Mapping Details pane in Figure 11-10, the author object maps to the authors table, and each property maps to the field with the same name. By changing the Name property for each field in the Properties pane, you can create a mapping that better explains what some of the fields represent.

![](img/855329d412afe94041d9d66af91073f1_489_0.png)

In addition, once you've changed the mapping, the code used to access the types reflects the new mapping (see Figure 11-11):

![](img/855329d412afe94041d9d66af91073f1_490_0.png)

FIGURE 11-11

```
```vbnet
Dim db As New PubsEntities
Dim SimpleQuery() =
    Dim author = From a In db.Authors
               Where a.State = "CA"
               Order By a.LastName, a.FirstName
               Select a

    For Each author In authors.ToList
        Console.WriteLine("{0} {1}: {2}", _
            author.FirstName,
            author.LastName,
            author.Street)
        Next
    End Sub
```
```

Code snippet from SimpleEF

Recall that the Entity Framework model included a number of navigation properties that represented the relationships between the defined classes, such as the titleauthors property on the title and author classes. These navigation properties — as their name implies — enable you to navigate between the classes in your queries. For example, you can query and return the books written by authors from California with the following query:

```
```vbnet
Dim titles = From ta In db.TitleAuthors
    Where ta.Author.State = "CA"
    Order By ta.Title.Title
    Select New With {.Title = ta.Title.Name,
        .FirstName = ta.Author.FirstName,
        .LastName = ta.Author.LastName,
        .PublishDate = ta.Title.PublishDate}

    For Each title In titles
        Console.WriteLine("{0} by {1} {2}, published {3:d}", _
            title.Title,
            title.FirstName,
            title.LastName,
            title.PublishDate)
        Next
```
```

Code snippet from SimpleEF

The process of navigating the query is made much easier if you start in the middle with the join table. In this case, we query the titleauthors table to retrieve the titles that have one or more authors from California.
