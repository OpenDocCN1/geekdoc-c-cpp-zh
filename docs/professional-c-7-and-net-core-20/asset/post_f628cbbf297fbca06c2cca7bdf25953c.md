
Console.WriteLine("UTF-32");
stream.Seek(4, SeekOrigin.Begin);
return Encoding.UTF32;
}
else if (bom[0] == 0xef && bom[1] == 0xbb)
{
    Console.WriteLine("UTF-16, little endian");
    stream.Seek(2, SeekOrigin.Begin);
    return Encoding.Unicode;
}
else if (bom[0] == 0xfe && bom[1] == 0xff)
{
    Console.WriteLine("UTF-16, big endian");
    stream.Seek(2, SeekOrigin.Begin);
    return Encoding.BigEndianUnicode;
}
else if (bom[0] == 0xff && bom[1] == 0xfe)
{
    Console.WriteLine("UTF-32");
    stream.Seek(2, SeekOrigin.Begin);
    return Encoding.UTF32;
}
else if (bom[0] == 0x2b && bom[1] == 0x2f && bom[2] == 0x76)
{
    Console.WriteLine("UTF-7");
    stream.Seek(3, SeekOrigin.Begin);
    return Encoding.UTF7;
}
stream.Seek(0, SeekOrigin.Begin);
return Encoding.Default;
```

The start of a file can begin with the characters FF and FE. The order of these bytes gives information about how the document is stored. Two-byte Unicode can be stored in little or big endian. With FF followed by FE, it's little endian, and when FE is followed by FF, it's big endian. This endianness goes back to mainframes by IBM that used big endian for byte ordering, and PDP11 systems from Digital Equipment that used little endian. Communicating across the network with computers that have different endianness requires changing the order of bytes on one side. Nowadays, the Intel CPU architecture uses little endian, and the ARM architecture allows switching between little and big endian.

What's the other difference between these encodings? With ASCII, 7 bits are enough for every character. Originally based on the English alphabet, ASCII offers lowercase, uppercase, and control characters. Extended ASCII makes use of the 8th bit to allow switching to language-specific characters. Switching is not as easy as it requires paying attention to the code map and also does not provide enough characters for some Asian languages. UTF-16 (Unicode Text Format) solves this by having 16 bits for every character. Because UTF-16 is still not enough for historical glyphs, UTF-32 uses 32 bits for every character. Although Windows NT 3.1 switched to UTF-16 for the default encoding (from Microsoft extension of ASCII before), most operating systems still use UTF-8. UTF-8, which was invented for the Plan 9 operating system and later became a format since 2007 (this superseded ASCII, which had been the most common character encoding before), UTF-8 uses a variable length for character definitions. One character is defined by using between 1 and 6 bytes. UTF-8 is detected by this character sequence at the beginning of a file: 0xEF, 0xBB, 0xBF.

## Reading Streams

After opening the file and creating the stream, the file is read using the Read method. This is repeated until the method returns 0. A string is created using the Encoder created from the GetEncoding method defined earlier. Do not forget to close the stream using the Dispose method. If possible, use the using statement—as is done with this code sample—to dispose the stream automatically (code file StreamsSample/Program.cs):

```
public static void ReadFileUsingFileStream(string fileName)
{
    const int BUFFER_SIZE = 256;
    using (var stream = new FileStream(fileName, FileMode.Open,
    FileAccess.Read, FileShare.Read))
    {
        ShowStreamInformation(stream);
        Encoding encoding = GetEncoding(stream);
        byte[] buffer = new byte[BUFFER_SIZE];
        bool completed = false;
        do
        {
            int nread = stream.Read(buffer, 0, BUFFER_SIZE);
            if (nread == 0) completed = true;
            if (nread < BUFFER_SIZE)
            {
                Array.Clear(buffer, nread, BUFFER_SIZE - nread);
            }
            string s = encoding.GetString(buffer, 0, nread);
            Console.WriteLine($"{nread} bytes");
            Console.WriteLine(s);
        } while (!completed);
    }
}
```

## Writing Streams

How streams can be written is demonstrated by writing a simple string to a text file. To create a stream that can be written to, the File.OpenWrite method can be used. This time a temporary filename is created with the help of Path.GetTempFileName. The default file extension defined by the GetTempFileName is changed to txt with Path.ChangeExtension (code file StreamSamples/Program.cs):

```
public static void WriteTextFile()
{
    string tempTextFileName = Path.ChangeExtension(Path.GetTempFileName(),
        ".txt");
    using (FileStream stream = File.OpenWrite(tempTextFileName))
    {
        //...
    }
}
```

When you're writing a UTF-8 file, the preamble needs to be written to the file. This can be done by sending the 3 bytes of the UTF-8 preamble to the stream with the WriteByte method:

```
stream.WriteByte(0xef);
stream.WriteByte(0xbf);
stream.WriteByte(0xbb);
```

There's an alternative for doing this. You don't need to remember the bytes to specify the encoding. The Encoding class already has this information. The GetPreamble method returns a byte array with the preamble for the file. This byte array is written using the Write method of the Stream class:

```
byte[] preamble = Encoding.UTF8.GetPreamble();
stream.Write(preamble, 0, preamble.Length);
```

Now the content of the file can be written. As the Write method requires byte arrays to write, strings need to be converted. For converting a string to a byte array with UTF-8, Encoding.UTF8.GetBytes does the job before the byte array is written:

```
string hello = "Hello, World!";
byte[] buffer = Encoding.UTF8.GetBytes(hello);
stream.Write(buffer, 0, buffer.Length);
Console.WriteLine($"File {stream.Name} written");
```

You can open the temporary file using an editor such as Notepad, and it will use the correct encoding.

## Copying Streams

Now let's combine reading and writing from streams by copying the file content. With the next code snippet, the readable stream is opened with File.OpenRead, and the writable stream is opened with File.OpenWrite. A buffer is read using the Stream.Read method and written with Stream.Write (code file StreamsSamples/Program.cs):

```
public static void CopyUsingStreams(string inputFile, string outputFile)
{
    const int BUFFER_SIZE = 4096;
    using (var inputStream = File.OpenRead(inputFile))
    using (var outputStream = File.OpenWrite(outputFile))
    {
        byte[] buffer = new byte[BUFFER_SIZE];
        bool completed = false;
        do
        {
            int nRead = inputStream.Read(buffer, 0, BUFFER_SIZE);
            if (nRead == 0) completed = true;
            outputStream.Write(buffer, 0, nRead);
        } while (!completed);
    }
}
```

To copy a stream, it's not necessary to write the code to read and write a stream. Instead, you can use the CopyTo method of the Stream class, as shown here (code file StreamSamples/Program.cs):

```
public static void CopyUsingStream2(string inputFile, string outputFile)
{
    using (var inputStream = File.OpenRead(inputFile))
    using (var outputStream = File.OpenWrite(outputFile))
    {
        inputStream.CopyTo(outputStream);
    }
}
```

## Using Random Access to Streams

Random access to streams provides an advantage in that—even with large files—you can access a specific position within the file in a fast way.

To see random access in action, the following code snippet creates a large file. This code snippet creates the file sampledata.data with records that are all the same length and contain a number, a text, and a random date. The number of records that is passed to the method is created with the help of the Enumerable.Range method. The select method creates an anonymous type that contains Number, Text, and Date properties. Out of these records, a string with #- and postfix is created, with a fixed length for every value and a separator between each value. The WriteAsync method writes the record to the stream (code file StreamSamples/Program.cs):

```
const string SampleFilePath = "./samplefile.data";
public static async Task CreateSamplefile(int nRecords)
{
    FileStream stream = File.Create(SampleFilePath);
    using (var writer = new StreamWriter(stream))
    {
        var r = new Random();
        var records = Enumerable.Range(0, nRecords).Select(x => new
        {
            Number = x,
```
