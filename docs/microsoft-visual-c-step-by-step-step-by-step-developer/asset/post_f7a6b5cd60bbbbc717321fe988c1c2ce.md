
application. The following example shows how to use the FileOpenPicker class to display the files in the user's Documents folder and wait while the user selects a single file from this list:

```
using Windows.Storage;
using Windows.Storage.Pickers;
...
FileOpenPicker fp = new FileOpenPicker();
fp.SuggestedStartLocation = PickerLocationId.DocumentsLibrary;
fp.ViewMode = PickerViewMode.List;
fp.FileTypeFilter.Add(".*");
StorageFile file = await fp.PickSingleFileAsync();
```

The key statement is the line that calls the PickSingleFileAsync method. This is the method that displays the list of files and allows the user to navigate around the file system and select a file. (The FileOpenPicker class also provides the PickMultipleFilesAsync method by which a user can select more than one file.) The value returned by this method is Task<StorageFile>, and the await operator extracts the StorageFile object from this result. The StorageFile class provides an abstraction of a file held on hard disk, and by using this class, you can open a file and read from it or write to it.

> Note Strictly speaking, the PickSingleFileAsync method returns an object of type IAsyncOperation<StorageFile>. WinRT uses its own abstraction of asynchronous operations and maps .NET Task objects to this abstraction; the Task class implements the IAsyncOperation interface. If you're programming in C#, your code is not affected by this transformation, and you can simply use Task objects without concerning yourself with how they get mapped to WinRT asynchronous operations.

File input/output (I/O) is another source of potentially slow operations. The StorageFile class implements several asynchronous methods by which these operations can be performed without affecting the responsiveness of an application. For example, in Chapter 5, after the user selects a file using a FileOpenPicker object, the code then opens this file for reading, asynchronously:

```
StorageFile file = await fp.PickSingleFileAsync();
...
var fileStream = await file.OpenAsync(FileAccessMode.Read);
```

One final example that's directly applicable to the exercises you've seen in this chapter and the previous one concerns writing to a stream. You might have noticed that although the time reported to generate the data for the graph is a few seconds, it can take up to twice that long for the graph to actually appear. This happens because of the way the data is written to the bitmap. The bitmap renders data held in a buffer as part of the WriteableBitmap object, and the AsStream extension method provides a Stream interface to this buffer. The data is written to the buffer via this stream by using the Write method, like this:

```
...
Stream pixelStream = graphBitmap.PixelBuffer.AsStream();
pixelStream.Seek(0, SeekOrigin.Begin);
pixelStream.Write(data, 0, data.Length);
...
```

Unless you've reduced the value of the pixelWidth and pixelHeight fields to save memory, the volume of data written to the buffer is just over 570 MB (15,000 * 10,000 * 4 bytes), so this Write operation can take a few seconds. To improve response time, you can perform this operation asynchronously by using the WriteAsync method:

```
await pixelStream.WriteAsync(data, 0, data.Length);
```

In summary, when you build applications for Windows, you should seek to exploit asynchronicity wherever possible.

## Tasks, memory allocation, and efficiency

Just because a method is tagged as async, it doesn't mean that it will always execute asynchronously. Consider the following method:

```
public async Task<int> FindValueAsync(string key)
{
    bool foundLocally = GetCachedValue(key, out int result);
    if (foundLocally)
    return result;

    result = await RetrieveValue(key); // possibly takes a long time
    AddItemToLocalCache(key, result);
    return result;
}
```

The purpose of this method is to look up an integer value associated with a string key. For example, you might be looking up a customer ID based on the customer's name, or you could be retrieving a piece of data based on a string containing an encrypted key. The FindValueAsync method implements the Cache-Aside pattern (see https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside for a detailed discussion of this pattern), whereby the results of a potentially lengthy calculation or lookup operation are cached locally when they are performed in case they're needed again in the near future. If the same key value is passed to a subsequent call of FindValueAsync, the cached data can be retrieved.

The Cache-Aside pattern uses the following helper methods (the implementations of these methods is not shown):

- **GetCachedValue** This method checks the cache for an item with the specified key and passes the item back if it's available in the out parameter. The return value of the method is true if the data was found in the cache, and false otherwise.

- **RetrieveValue** This method runs if the item was not found in the cache. It performs the calculation or lookups necessary to find the data and returns it. This method could potentially take a significant time to run, so it is performed asynchronously.

- **AddItemToLocalCache** This method adds the specified item to the local cache in case it is requested again. This will save the application from having to perform the expensive RetrieveValue operation again.

In an ideal world, the cache will account for the vast majority of the data requested over the lifetime of the application, and the number of times it is necessary to invoke RetrieveValue should become shrinking small.

Now consider what happens each time your code calls the FindValueAsync method. In most cases, the work will be performed synchronously. (It finds the data in cache.) The data is an integer, but it’s returned wrapped in a Task<int> object. Creating and populating this object, and then retrieving the data from this object when the method returns, requires more effort in terms of processing power and memory allocation than simply returning an int. Caters to this situation by providing the ValueTask generic type. You use it to specify the return type of an async method, but the return value is marshaled as a value type on the stack rather than a reference on the heap:

```
public async ValueTask<int> FindValueAsync(string key)
{
    bool foundLocally = GetCachedValue(key, out int result);
    if (foundLocally)
    {
        return result;
    }

    result = await RetrieveValue(key); // possibly takes a long time
    AddItemToLocalCache(key, result);
    return result;
}
```

This doesn’t mean that you should always use ValueTask rather than Task. If an asynchronous method actually performs the await operation, then using ValueTask can decrease the efficiency of your code quite significantly for reasons that I don’t have time or space to go into here. So, in general, consider returning a ValueTask object only if the vast majority of the calls to an async method are likely to be performed synchronously; otherwise, stick to the Task type.

> Note To use the ValueTask type, you must use the NuGet Package Manager to add the System.Threading.Tasks.Extensions package to your project.

## The IAsyncResult design pattern in earlier versions of .NET

Asynchronicity has long been recognized as a key element in building responsive applications with .NET, and the concept predates the introduction of the Task class in version 4.0 of the .NET Framework. Microsoft introduced the IAsyncResult design pattern based on the AsyncCallback delegate type to handle these situations.

The exact details of how this pattern works are beyond the scope of this book, but from a programmer’s perspective, the implementation of this pattern meant that many types in the .NET class library exposed long-running operations in two ways:

- In a synchronous form consisting of a single method
- In an asynchronous form that used a pair of methods, named BeginOperationName and EndOperationName, where OperationName specified the operation being performed
