Some infrastructure is needed for creating the tasks and signaling when the map is ready, and the data is written. The name of the map and ManualResetEventSlim objects are defined as a member of the Program class (code file MemoryMappedFilesSample/Program.cs):

```
private ManualResetEventSlim _mapCreated =
    new ManualResetEventSlim(initialState: false);

private ManualResetEventSlim _dataWrittenEvent =
    new ManualResetEventSlim(initialState: false);

private const string MAPNAME = "SampleMap";
```

Tasks are started within the Main method with the Task.Run method:

```
public void Run()
{
    Task.Run(() => WriterAsync());
    Task.Run(() => Reader());
    Console.WriteLine("Tasks started");
    Console.ReadLine();
}
```

Now let's create readers and writers using accessors.

# Using Accessors to Create Memory Mapped Files

To create a memory-based memory mapped file, the writer invokes the MemoryMappedFile.CreateOrOpen method. This method either opens the object with the name specified with the first parameter, or it creates a new one if it doesn't exist. To open existing files, you can use the method openExisting. For accessing physical files, you can use the method CreateFromFile.

Other parameters used in the sample code are the size of the memory mapped file and the access needed. After the memory mapped file is created, the event _mapCreated is signaled to give other tasks the information that the memory mapped file is created and can be opened. Invoking the method CreateViewAccessor returns a MemoryMappedViewAccessor to access the shared memory. With the view accessor, you can define an offset and size that is used by this task. Of course, the maximum size that you can use is the size of the memory mapped file itself. This view is used for writing; thus, the file access is set to MemoryMappedFileAccess.Write.

Next, you can write primitive data types to the shared memory using overloaded Write methods of the MemoryMappedViewAccessor. The Write method always needs position information designating where the data should be written to. After all the data is written, an event is signaled to inform the reader that it is now possible to start reading (code file MemoryMappedFilesSample/Program.cs):

```
private async Task WriteAsync()
{
    try
    {
        using (MemoryMappedFile mappedFile = MemoryMappedFile.CreateOrOpen(
            MAPNAME, 10000, MemoryMappedFileAccess.ReadWrite))
        {
            _mapCreated.Set(); // signal shared memory segment created
            Console.WriteLine("shared memory segment created");
            using (MemoryMappedViewAccessor accessor = mappedFile.CreateViewAccessor(
                0, 10000, MemoryMappedFileAccess.Write))
            {
                for (int i = 0, pos = 0; i < 100; i++, pos += 4)
                {
                    accessor.Write(pos, i);
                    Console.WriteLine($"written {i} at position {pos}");
                    await Task.Delay(10);
                }
            }
        }
    }
}
```