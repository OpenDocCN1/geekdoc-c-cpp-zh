```
public Task<bool> DeleteAsync(int id)
{
    Book bookToDelete = _books.Find(b => b.BookId == id);
    if (bookToDelete == null)
    {
        return Task.FromResult<bool>(_books.Remove(bookToDelete));
    }
    return Task.FromResult<bool>(false);
}
```

```
public Task<Book> GetItemAsync(int id) =>
    Task.FromResult(_books.Find(b => b.BookId == id));
```

```
public Task<IEnumerable<Book>> GetItemsAsync() =>
    Task.FromResult<IEnumerable<Book>>(_books);
```

```
public Task<bool> UpdateAsync(Book item)
{
    Book bookToUpdate = _books.Find(b => b.BookId == item.BookId);
    int ix = books.IndexOf(bookToUpdate);
    _books[ix] = item;
    return Task.FromResult<bool>(_books[ix]);
}
```

```
public Task<Book> AddAsync(Book item)
{
    item.BookId = _books.Select(b => b.BookId).Max() + 1;
    _books.Add(item);
    return Task.FromResult(item);
}
```

NOTE The repository defines asynchronous methods, although they are not needed in this case because books are retrieved and updated only within memory. The methods are defined asynchronously because repositories for accessing the ASP.NET Core Web API are asynchronous in nature.

# SERVICES

To get the books from the repository, you use a service, and you can use it across multiple view models that access the same data. Thus, the service is a good place to share data between view models.

The sample service for the books implements the generic interface IItemsService. This interface defines the Items property of a type observableCollection. ObservableCollection implements the interface INotifyCollectionChanged for notifications when the collection changes. The interface IItemsService also defines the SelectedItem property and change notification with the event SelectedItemChanged. Aside from that, the methods RefreshAsync, AddOrUpdateAsync, and DeleteAsync are methods that need to be implemented by the service class (code in the Framework/Services/IItemsService.cs):

```
public interface IItemsService<T>
{
    Task RefreshAsync();
    Task<> AddOrUpdateAsync<T item>;
    Task DeleteAsync(T item);
}
```