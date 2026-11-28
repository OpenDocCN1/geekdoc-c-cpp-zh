to grab a chunk of the data and write it to the file before continuing to the next chunk. But that requires a different approach.

We can solve this problem with streams. A stream is a collection of data that you typically work with a little at a time. Streams do not usually allow jumping around in the stream. They are like a conveyor belt that lets you look at each item as it goes by.

There are many different flavors of streams in the .NET world, and all of them are derived from the System.IO.Stream class. The flavor we care about here is FileStream, which reads or writes data to a file. Other stream types work with memory, the network, etc.

Streams are very low level. You can read and write bytes, and that's it. Most of the time, you want something smarter when working with a stream. This limitation is usually addressed by using another object that “wraps” the stream and provides you with a more sophisticated interface. The wrapper translates your requests to the lower level that streams require.

For example, the File class can give you a FileStream object to read or write to a file. We can then wrap a StreamReader around that to give us a better set of methods to work with than what a plain Stream or FileStream provides:

```
FileStream stream = File.Open("Settings.txt", FileMode.Open);
StreamReader reader = new StreamReader(stream);
while (!reader.EndOfStream)
    Console.WriteLine(reader.ReadLine());
reader.Close();
```

For writing, StreamWriter is your friend:

```
FileStream stream = File.Open("Settings.txt", FileMode.Create);
StreamWriter writer = new StreamWriter(stream);
writer.Write("IsFullScreen=");
writer.WriteLine(true);
writer.Close();
```

Note the file mode supplied as the second parameter on each of those File.Open calls. StreamWriter’s Write and WriteLine methods are almost like Console’s.

With this approach, our reading and writing do not need to happen all at once. We can read and write in small chunks over time, which is the main reason for using streams over the simpler WriteAllLines and ReadAllLines. Additionally, we can pass the Stream Writer or StreamReader (or just the raw stream) to other methods or objects. This ability lets you break complex serialization and deserialization in whatever way your design needs.

The BinaryReader and BinaryWriter classes are similar but use binary representations instead of text. Binary formats are typically much more compact but are also not easy for a human to open and read. For example, you could use writer.Write(1001), which writes the int value 1001 into 4 bytes in binary, then use reader.ReadInt32(), which assumes the next four bytes are an int and decodes them as such.

Working with streams is far trickier than File.ReadAllText-type methods. For example, it is easy to accidentally leave a file open or close it too early. (Notably, all of these stream-related objects implement IDisposable, and should be disposed of when done, as described in Level 47.) I recommend using the simpler file methods when practical to avoid this complexity, especially if you are new to programming.