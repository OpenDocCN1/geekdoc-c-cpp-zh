In addition, once you've changed the mapping, the code used to access the types reflects the new mapping (see Figure 11-11):

![](bbox=[0.14, 0.13, 0.6, 0.3])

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