
On renaming the file, additional information is received with the RenamedEventArgs parameter. This type derives from FileSystemEventArgs and defines additional information about the original name of the file:

```
private static void OnFileRenamed(object sender, RenamedEventArgs e)
{
    Console.WriteLine("*File {e.OldName} {e.ChangeType} to {e.Name}*");
}
```

When you start the application by specifying a folder to watch and *.txt as the filter, the following is the output after creating the file sample1.txt, adding content, renaming it to sample2.txt, and finally deleting it:

```
watching file changes...
file New Text Document.txt Created
file New Text Document.txt Renamed to sample1.txt
file sample1.txt Changed
file sample1.txt Changed
file sample1.txt Renamed to sample2.txt
file sample2.txt Deleted
```

## WORKING WITH MEMORY MAPPED FILES

Memory mapped files enable you to access files or shared memory from different processes. There are several scenarios and features with this technology:

- Fast random access to huge files using maps of the file
- Sharing of files between different processes or tasks
- Sharing of memory between different processes or tasks
- Using accessors to directly read and write from memory positions
- Using streams to read and write

The memory mapped files API allows you to use either a physical file or shared memory—where the system's page file is used as a backing store. The shared memory can be bigger than the available physical memory, so a backing store is needed. You can create a memory mapped file to a specific file or shared memory. With either of these options, you can assign a name for the memory map. Using a name allows different processes to have access to the same shared memory.

After you've created the memory map, you can create a view. A view is used to map a part of the complete memory mapped file to access it for reading or writing.

The MemoryMappedFilesSample makes use of the following namespaces:

- System
- System.IO
- System.IO.MemoryMappedFiles
- System.Threading
- System.Threading.Tasks

The sample application demonstrates working with a memory mapped file using both view accessors and streams using multiple tasks. One task creates the memory mapped file and writes data to it; the other task reads data.

> NOTE The sample code makes use of tasks and events. Read Chapter 21, “Tasks and Parallel Programming,” for more information about tasks, and synchronization between tasks.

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

## Using Accessors to Create Memory Mapped Files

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
    _dataWrittenEvent.Set(); // signal all data written
    Console.WriteLine("data written");
}
catch (Exception ex)
{
    Console.WriteLine($"writer {ex.Message}");
}
```

The reader first waits for the map to be created before opening the memory mapped file using MemoryMappedFile.OpenExisting. The reader just needs read access to the map. After that, similar to the writer before, a view accessor is created. Before reading data, you wait for the _dataWrittenEvent to be set. Reading is similar to writing in that you supply a position where the data should be accessed, but different Read methods, such as ReadInt32, are defined for reading the different data types:

```
private void Reader()
{
    try
    {
        Console.WriteLine("reader");
        _mapCreated.Wait();
        Console.WriteLine("Reader starting");
        using (MemoryMappedFile mappedFile = MemoryMappedFile.OpenExisting(
            MAPNAME, MemoryMappedFileRights.Read))
        {
            using (MemoryMappedViewAccessor accessor = mappedFile.CreateViewAccessor(
                0, 10000, MemoryMappedFileAccess.Read))
            {
                _dataWrittenEvent.Wait();
                Console.WriteLine("reading can start now");
                for (int i = 0; i < 400; i += 4)
                {
                    int result = accessor.ReadInt32(i);
                    Console.WriteLine($"reading {result} from position {i}");
                }
            }
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine($"reader {ex.Message}");
    }
}
```

When you run the application, you might see output such as this:

```
reader
reader starting
tasks started
After segment created
written 0 at position 0
written 1 at position 4
written 2 at position 8
...
written 99 at 396
data written
reading can start now
reading 0 from position 0
reading 1 from position 4
...
```

## Using Streams to Create Memory Mapped Files

Instead of writing primitive data types with memory mapped files, you can instead use streams. Streams enable you to use readers and writers, as described earlier in this chapter. Now create a writer to use a StreamWriter. The method CreateViewStream from the MemoryMappedFile returns a MemoryMappedViewStream. This method is very similar to the CreateViewAccessor method used earlier in this chapter. The difference is that instead of the other stream types, it is convenient to use features of streams. The WriteLineAsync method is then used to write a stream. As the StreamWriter caches writes, the stream position is not updated with every write; it’s updated only when the writer writes blocks. For flushing the cache with every write, you set the AutoFlush property of the StreamWriter to true (code file MemoryMappedFilesSample/Program.cs):

```
private async Task WriterUsingStreams()
{
    try
    {
        using (MemoryMappedFile mappedFile = MemoryMappedFile.CreateOrOpen(
            MAPNAME, 10000, MemoryMappedFileAccess.ReadWrite))
        {
            _mapCreated.Set(); // signal shared memory segment created
            Console.WriteLine("shared memory segment created");
            MemoryMappedViewStream stream = mappedFile.CreateViewStream(
                0, 10000, MemoryMappedFileAccess.Write);
            using (var writer = new StreamWriter(stream))
            {
                writer.AutoFlush = true;
                for (int i = 0; i < 100; i++)
                {
                    string s = $"some data {i}";
                    Console.WriteLine($"writing {s} at {stream.Position}");
                    await writer.WriteLineAsync(s);
                }
                _dataWrittenEvent.Set(); // signal all data written
                Console.WriteLine("data written");
            }
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine($"writer {ex.Message}");
    }
}
```

The reader similarly creates a mapped view stream with CreateViewStream, but this time for read access. Now it’s possible to use StreamReader methods to read content from the shared memory:

```
private async Task ReaderUsingStreams()
{
    try
    {
        Console.WriteLine("reader");
        _mapCreated.Wait();
        Console.WriteLine("reader starting");
        using (MemoryMappedFile mappedFile = MemoryMappedFile.OpenExisting(
            MAPNAME, MemoryMappedFileRights.Read))
        {
            MemoryMappedViewStream stream = mappedFile.CreateViewStream(
                0, 10000, MemoryMappedFileAccess.Read);
            using (var reader = new StreamReader(stream))
            {
                _dataWrittenEvent.Wait();
```
