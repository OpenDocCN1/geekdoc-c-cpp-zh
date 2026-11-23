# # Client and Server Evaluation

Not every part of a query can be converted to a SQL statement and thus run on the server. Some parts need to run on the client. EF Core allows for a transparent client and server evaluation. If a query cannot be resolved, it automatically runs on the client. This has a big advantage for using different providers. For example, with one provider the query can be completely evaluated on the server. Using a different provider that doesn’t translate all queries, the program still runs, but some parts are now evaluated on the client.

Let’s get into one example with a n-to-n relationship. The Book type is related to the Author type with a relationship entity. One book can be written by multiple authors, and one author can write multiple books.

The following code snippet accesses the Book objects via the Books property. The Where method is used for filtering, and the OrderBy method defines the order. With the Select method, the result is defined— including a relation to the authors using the BookAuthors property:

```
```csharp
var books = context.Books
    .Where(b => b.Title.StartsWith("Pro*"))
    .OrderBy(b => b.Title)
    .Select(b => new
    {
        b.Title,
        Authors = b.BookAuthors
    });
```
```

All this is translated using EF Core 2.0 to a SQL statement. The evaluation happens completely on the server, translating Where, OrderBy, and Select with the relation, using SELECT, INNER JOIN, WHERE, and ORDER BY:

```
```sql
SELECT [b].[BookAuthors].[BookId], [b].[BookAuthors].[AuthorId]
FROM [BookAuthors] AS [b].[BookAuthors]
INNER JOIN
SELECT [b0].[Id], [BookId], [b0].[Title]
FROM [Books] AS [b0]
WHERE [b0].[Title] LIKE 'N'Pro' + 'N%' AND (LEFT([b0].[Title], LEN(N'Pro')) =
N'Pro') ON [b].[BookAuthors].[BookId] = [t].[BookId]
ORDER BY [t].[Title], [t].[BookId]
```
```

If the SELECT statement is modified to return a comma-separated string containing the authors, the result is very different. This is done in the following code snippet: a string is assigned to the Authors property. Using the relation BookAuthors, just the FirstName and LastName properties of the authors are selected, and string.Join joins the list to a single string (code file BookSample/QuerySamples.cs):

```
```csharp
var books = context.Books
    .Where(b => b.Title.StartsWith("Pro*"))
    .OrderBy(b => b.Title)
    .Select(b => new
    {
        b.Title,
        Authors = string.Join(", ", b.BookAuthors.Select(a =>
        $"{a.Author.FirstName} {a.Author.LastName}").ToArray())
    });
```
```

EF Core 2.0 cannot translate this query to a SQL statement. Logging information from EF Core shows this warning:

```
```
warn: Microsoft.EntityFrameworkCore.Query[20500]
    The LINQ expression 'Join Author.Author in value(
    Microsoft.EntityFrameworkCore.Query.Internal.EntityQueryable`1[
    BooksSample.Book]) on property[a] (AuthorId) equals
    Property[a.Author], 'AuthorId''
    could not be translated and will be evaluated locally.
```
```