+   System.IO
+   System.IO.Compression
+   System.Text

# # Using the Deflate Stream

As explained earlier, a feature from streams is that you can chain them. To compress a stream, all that’s needed is to create DeflateStream and pass another stream (in this example, the outputStream to write a file) to the constructor, with the argument CompressionMode.Compress for compression. Writing to this stream either using the Write method or by using other features, such as the CopyTo method as shown in this code snippet, is all that’s needed for file compression (code file CompressFileSample/Program.cs):

```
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

```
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