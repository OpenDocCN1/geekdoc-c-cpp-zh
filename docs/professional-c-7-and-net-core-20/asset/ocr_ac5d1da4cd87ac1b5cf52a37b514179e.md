```
Title = TestTitle,
                    Publisher = APublisher
                });
                private Book _expectedBook = new Book
                {
                    BookId = 1,
                    Title = TestTitle,
                    Publisher = APublisher
                };
                private Book _notInRepositoryBook = new Book
                {
                    BookId = 42,
                    Title = TestTitle,
                    Publisher = APublisher
                };
                private Book _updatedBook = new Book
                {
                    BookId = 1,
                    Title = UpdatedTestTitle,
                    Publisher = APublisher
                };

                public BooksServiceTest()
                {
                    var mock = new BooksRepository();
                    mock.Setup(repository =>
                    repository.AddAsync(_newBook)).ReturnsAsync(_expectedBook);
                    mock.Setup(repository =>
                    repository.AddAsync(_notInRepositoryBook)).ReturnsAsync(null as Book);
                    mock.Setup(repository =>
                    repository.UpdateAsync(_updatedBook)).ReturnsAsync(_updatedBook);

                    _booksService = new BooksService(mock.Object);
                }
                // ...
```

> NOTE The IDisposable interface is explained in detail in Chapter 17, “Managed and Unmanaged Memory.”

The first unit test implemented—AddOrUpdateBookAsync_ThrowsForNull—verifies that an ArgumentNullException is thrown in case null is passed to the AddOrUpdateBookAsync method. The implementation just needs the _booksService member variable that is instantiated within the constructor, but it doesn’t need the mocking setup. This code sample also shows that unit test methods can be implemented as asynchronous methods that return a Task (code file MockingSamples/BooksLib.Tests/Services/BooksServiceTest.cs):

```
[Fact]
public async Task AddOrUpdateBookAsync_ThrowsForNull()
{
    // arrange
    Book book = null;
    // act and assert
    await Assert.ThrowsAsync<ArgumentNullException>(() =>
    _booksService.AddOrUpdateBookAsync(null));
}
```

The unit test method AddOrUpdateBook_AddedBookReturnsFromRepository adds a new book (variable _newBook) to the service and expects the book _expectedBook to be returned. Within the implementation