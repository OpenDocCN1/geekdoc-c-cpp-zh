To do some real asynchronous I/O, a much older and more basic API in the FileStream class needs to be used:

```
```csharp
public Task<int> CountWords(string filename)
{
    var fileInfo = new FileInfo(filename);
    var stream = new FileStream(filename, FileMode.Open);
    var buffer = new byte[fileInfo.Length];
    return Task.Factory.FromAsync(stream.BeginRead, stream.EndRead,
        buffer, 0, buffer.Length, null)
        .ContinueWith(__ =>
        {
            stream.Close();
            return Encoding.UTF8.GetString(buffer).Split(' ').Length;
        }));
}
```
```

There was only a single asynchronous method available for reading files and it only allowed us to read the file contents as an array of bytes, therefore we are decoding the text ourselves.

Also, the above code reads the whole file at once which doesn't scale well for large files. And we're still using the FromAsync helper method which was only introduced in .NET framework 4 along with the Task class itself. Before that, we were stuck with directly using the asynchronous programming model pattern (APM) everywhere in our code, having to call the BeginOperation and EndOperation method pairs for each asynchronous operation.

No wonder, asynchronous I/O was rarely used before C# 5.0!

In 2010, C# 4.0 was released. It was focused on dynamic binding to make interoperability with COM and dynamic languages simpler. Since Microsoft Office and many other large applications can now be extended by using the .NET framework directly without depending on COM interoperability, we don't see much use of dynamic binding in C# code today.

Still, there was an important feature added at the same time, which became an integral part of the language and is commonly used today without giving it any special thought: **optional and named parameters**. They are a great alternative to writing many overloads of the same function: