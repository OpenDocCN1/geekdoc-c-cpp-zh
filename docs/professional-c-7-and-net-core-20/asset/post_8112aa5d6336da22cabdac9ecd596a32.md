
To read the file again, you can use a BinaryReader. This class defines methods to read all the different types, such as ReadDouble, ReadInt32, ReadInt64, and ReadString, which are shown here:

```csharp
public static void ReadFileUsingBinaryReader(string binFile)
{
    var inputStream = File.Open(binFile, FileMode.Open);
    using (var reader = new BinaryReader(inputStream))
    {
        double d = reader.ReadDouble();
        int i = reader.ReadInt32();
        long l = reader.ReadInt64();
        string s = reader.ReadString();
        Console.WriteLine("{0} {1} {2} {3}", i, l, d, s);
    }
}
```

The order for reading the file must match exactly the order in which it has been written. Creating your own binary format, you need to know what and how it is stored and read accordingly. The older Microsoft Word document was using a binary file format, whereas the newer .docx file extension is a zip file. How zip files can be read and written is explained in the next section.

## COMPRESSING FILES

.NET includes types to compress and decompress streams using different algorithms. You can use DeflateStream, GZipStream, and BrotliStream to compress and decompress streams; the ZipArchive class enables you to create and read ZIP files.

Both DeflateStream and GZipStream use the same algorithm for compression (in fact, GZipStream uses DeflateStream behind the scenes), but GZipStream adds a cyclic redundancy check to detect data corruption. Brotli is a relatively new open-source compression algorithm from Google. The speed of Brotli is similar to deflate, but it offers a better compression. Contrary to most other compression algorithms, it uses a dictionary for often-used words for better compression. Nowadays this algorithm is supported by most modern browsers.

Using a zip file has the advantage that you can compress files to an archive (with ZipArchive), and you can open this archive directly with Windows Explorer; it’s been built in to Windows since 1998. You can’t open a gzip archive with Windows Explorer; you need third-party tools for gzip.

> NOTE The algorithm used by DeflateStream and GZipStream is the deflate algorithm. This algorithm is defined by RFC 1951 (https://tools.ietf.org/html/rfc1951). This algorithm is widely thought to be not covered by patents, which is why it is in widespread use.
> Brotli is available on GitHub at https://github.com/google/brotli and defined by RFC 7932 (https://tools.ietf.org/html/rfc7932).

The sample code for CompressFileSample makes use of the following dependency and namespaces:

- Dependency
- System.IO.Compression.Brotli

- Namespaces
- System
- System.Collections.Generic
- System.IO
- System.IO.Compression
- System.Text

### Using the Deflate Stream

As explained earlier, a feature from streams is that you can chain them. To compress a stream, all that’s needed is to create DeflateStream and pass another stream (in this example, the outputStream to write a file) to the constructor, with the argument CompressionMode.Compress for compression. Writing to this stream either using the Write method or by using other features, such as the CopyTo method as shown in this code snippet, is all that’s needed for file compression (code file CompressFileSample/Program.cs):

```csharp
public static void CompressFile(string fileName, string compressedFileName)
{
    using (FileStream inputStream = File.OpenRead(fileName))
    {
        FileStream outputStream = File.OpenWrite(compressedFileName);
        using (var compressStream = new DeflateStream(outputStream, CompressionMode.Compress))
        {
            inputStream.CopyTo(compressStream);
        }
    }
}
```

To decompress the deflate-compressed file again, the following code snippet opens the file using a FileStream and creates the DeflateStream object with CompressionMode.Decompress passing the file stream for decompression. The Stream.CopyTo method copies the decompressed stream to a MemoryStream. This code snippet then makes use of a StreamReader to read the data from the MemoryStream and write the output to the console. The StreamReader is configured to leave the assigned MemoryStream open (using the leaveOpen option), so the MemoryStream could also be used after closing the reader:

```csharp
public static void DecompressFile(string fileName)
{
    FileStream inputStream = File.OpenRead(fileName);
    using (MemoryStream outputStream = new MemoryStream())
    using (var compressStream = new DeflateStream(inputStream,
    CompressionMode.Decompress))
    {
        compressStream.CopyTo(outputStream);
        outputStream.Seek(0, SeekOrigin.Begin);
        using (var reader = new StreamReader(outputStream, Encoding.UTF8,
        detectEncodingFromByteOrderMarks: true, bufferSize: 4096,
        leaveOpen: true))
        {
            string result = reader.ReadToEnd();
            Console.WriteLine(result);
        }
    } // you could use the outputStream after the StreamReader is closed
}
```

### Using Brotli

Using BrotliStream, compression with Brotli is like using deflate. You just need to add the NuGet package System.IO.Compression.Brotli and instantiate the BrotliStream class (code file CompressionSample/Program.cs):

```csharp
public static void CompressFileWithBrotli(string fileName,
    string compressedFileName)
{
    using (FileStream inputStream = File.OpenRead(fileName))
    {
        FileStream outputStream = File.OpenWrite(compressedFileName);
        using (var compressStream =
        new BrotliStream(outputStream, CompressionMode.Compress))
        {
            inputStream.CopyTo(compressStream);
        }
    }
}
```

Decompression works accordingly using BrotliStream:

```csharp
public static void DecompressFileWithBrotli(string fileName)
{
    FileStream inputStream = File.OpenRead(fileName);
    using (MemoryStream outputStream = new MemoryStream())
    using (var compressStream = new BrotliStream(inputStream,
    CompressionMode.Decompress))
    {
        compressStream.CopyTo(outputStream);
        outputStream.Seek(0, SeekOrigin.Begin);
        using (var reader = new StreamReader(outputStream, Encoding.UTF8,
        detectEncodingFromByteOrderMarks: true, bufferSize: 4096,
        leaveOpen: true))
        {
            string result = reader.ReadToEnd();
            Console.WriteLine(result);
        }
    }
}
```

### Zipping Files

Today, the ZIP file format is the standard for many different file types. Word documents (docx) as well as NuGet packages are all stored as a ZIP file. With .NET, it’s easy to create a ZIP archive.

For creating a ZIP archive, you can create an object of ZipArchive. A ZipArchive contains multiple ZipArchiveEntry objects. The ZipArchive class is not a stream, but it uses a stream to read or write to this is similar to the reader and writer classes discussed earlier. The following code snippet creates a ZipArchive that writes the compressed content to the file stream opened with File.OpenWrite. What’s added to the ZIP archive is defined by the directory passed. Directory.EnumerateFiles enumerates all the files in the directory and creates a ZipArchiveEntry object for every file. Invoking the Open method creates a Stream object. With the CopyTo method of the Stream that is read, the file is compressed and written to the ZipArchiveEntry (code file CompressionSample/Program.cs):

```csharp
public static void CreateZipFile(string directory, string zipFile)
{
    FileStream zipStream = File.OpenWrite(zipFile);
    using (var archive = new ZipArchive(zipStream, ZipArchiveMode.Create))
    {
        IEnumerable<string> files = Directory.EnumerateFiles(
            directory, "", SearchOption.TopDirectoryOnly);
        foreach (var file in files)
        {
            ZipArchiveEntry entry = archive.CreateEntry(Path.GetFileName(file));
            using (FileStream inputStream = File.OpenRead(file))
            using (Stream outputStream = entry.Open())
            {
                inputStream.CopyTo(outputStream);
            }
        }
    }
}
```

## WATCHING FILE CHANGES

With FileSystemWatcher, you can monitor file changes. Events are fired on creating, renaming, deleting, and changing files. This can be used in scenarios where you need to react on file changes—for example, with a server when a file is uploaded, or in a case where a file is cached in memory and the cache needs to be invalidated when the file changes.

As FileSystemWatcher is easy to use, let’s directly get into a sample. The sample code for FileMonitor makes use of the following namespaces:

- System.IO

The sample code starts watching files in the method WatchFiles. Using the constructor of the FileSystemWatcher, you can supply the directory that should be watched. You can also provide a filter to filter only specific files that match with the filter expression. When you set the property IncludeSubdirectories, you can define whether only the files in the specified directory should be watched or whether files in subdirectories should also be watched. With the Created, Changed, Deleted, and Renamed events, event handlers are supplied. All of these events are of type FileSystemEventHandler with the exception of the Renamed event that is of type RenamedEventHandler. RenamedEventHandler derives from FileSystemEventHandler and offers additional information about the event (code file FileMonitor/Program.cs):

```csharp
private static void WatchFiles(string path, string filter)
{
    _watcher = new FileSystemWatcher(path, filter)
    {
        IncludeSubdirectories = true
    };
    _watcher.Created += OnFileChanged;
    _watcher.Changed += OnFileChanged;
    _watcher.Deleted += OnFileChanged;
    _watcher.Renamed += OnFileChanged;
    _watcher.EnableRaisingEvents = true;
    Console.WriteLine("watching file changes...");
}
```

The information that is received with a file change is of type FileSystemEventArgs. It contains the name of the file that changed as well as the kind of change that is an enumeration of type WatcherChangeTypes:

```csharp
private static void OnFileChanged(object sender, FileSystemEventArgs e)
{
    Console.WriteLine($"file {e.Name} {e.ChangeType}");
}
```
