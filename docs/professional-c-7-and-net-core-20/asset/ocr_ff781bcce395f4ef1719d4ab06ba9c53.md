![](bbox=[0.14, 0.08, 0.61, 0.4])

FIGURE 26-3

The User type is similarly defined. Besides having a Name property, the User type defines three different relationships to the Book type (code file RelationUsingFluentAPI/User.cs):

```
public class User
{
    public int UserId { get; set; }
    public string Name { get; set; }
    public List<Book> WrittenBooks { get; set; }
    public List<Book> ReviewedBooks { get; set; }
    public List<Book> EditedBooks { get; set; }
    public List<Book> VettedBooks { get; set; }
}
```

The Chapter class has a relation to the Book class. However, the Chapter class is different from the Book class because the Chapter class also defines a property to associate a foreign key: BookId (code file RelationUsingFluentAPI/Chapter.cs):

```
public class Chapter
{
    public int ChapterId { get; set; }
    public int Number { get; set; }
    public string Title { get; set; }
    public Book Book { get; set; }
    public int BookId { get; set; }
}
```

The mapping between the model types is now defined in the OnModelCreating method of the BooksContext. The Book class is associated with multiple Chapter objects; this is defined using HasMany and WithOne. The Chapter class is associated with one Book object; this is defined using HasOne and WithMany. Because there's also a foreign key property in the Chapter class, the method HasForeignKey is used to specify this key (code file RelationUsingFluentAPI/BooksContext.cs):

```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Book>()
    .HasMany(b => b.Chapters)
    .WithOne(c => c.Book);
}
```