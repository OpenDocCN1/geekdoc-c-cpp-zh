are defined of type int? to make them optional. With mandatory relations, EF Core creates a cascading delete; when the Book is deleted, the related author, editor, and reviewer are deleted as well (code file RelationUsingAnnotations/Book.cs):

```
```csharp
public class Book
{
    public int BookId { get; set; }
    public string Title { get; set; }
    public List<Chapter> Chapters { get; set; } = new List<Chapter>();

    public int AuthorId { get; set; }
    [ForeignKey(nameof(AuthorId))]
    public User Author { get; set; }
    public int? ReviewerId { get; set; }
    [ForeignKey(nameof(ReviewerId))]
    public User Reviewer { get; set; }
    public int? EditorId { get; set; }
    [ForeignKey(nameof(EditorId))]
    public User Editor { get; set; }
    public Project ProjectEditor { get; set; }
}
```
```

The User class now has major associations with the Book type. The WrittenBooks property lists all books for the user where the user is added as author. Similarly, the ReviewedBooks and EditedBooks properties are related with the Book type just on the Reviewer and the ProjectEditor properties. The properties need to be annotated with the InverseProperty attribute if more than one relation between the same types exists. With this attribute, the related property on the other side of the relation is specified (code file RelationUsingAnnotations/User.cs):

```
```csharp
public class User
{
    public int UserId { get; set; }
    public string Name { get; set; }
    [InverseProperty("Author")]
    public List<Book> WrittenBooks { get; set; }
    [InverseProperty("Reviewer")]
    public List<Book> ReviewedBooks { get; set; }
    [InverseProperty("Editor")]
    public List<Book> ProjectEditor { get; set; }
}
```
```

Figure 26-3 shows the relations of the generated tables in SQL Server. The Books table is associated with the Chapters table as in the previous sample. Now, the Users table has three associations with the Books table.

# Relationships Using Fluent API

The most powerful way to specify relations is by using the fluent API. Using the fluent API, one-to-one relationships are defined with the methods HasOne and WithOne, whereas one-to-many relationships are defined by the methods HasOne and WithMany, and many-to-one relationships are defined by HasMany and WithOne.

With the following code sample, the model types do not include any annotations on the database schema. The Book class is a simple POCO type that defines properties for a book information including relation properties (code file RelationUsingFluentAPI/Book.cs):

```
```csharp
public class Book
{
    public int BookId { get; set; }
    public string Title { get; set; }
    public List<Chapter> Chapters { get; set; } = new List<Chapter>();

    public User Author { get; set; }
    public User Reviewer { get; set; }
    public User Editor { get; set; }
}
```
```