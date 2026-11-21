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