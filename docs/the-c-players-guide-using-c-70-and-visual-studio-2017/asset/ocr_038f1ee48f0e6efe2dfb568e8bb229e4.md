```
reader.Close();
```

We start by opening the file, this time with the OpenRead method. We then wrap the FileStream object in a TextReader, and then we're ready to start reading.

To read in a single character, you can use the Read() method. It returns an int, so you'll need to cast it to a char. (-1 is returned if the end of the file has been reached.)

There is another overload of the Read method that allows you to read in many characters at once, if you know how many you want to read in. You can see from the above example that to do this, you need to create a char array to store the characters in. (The 0 and 2 that are passed in to Read are the spot in the buffer to start writing at and the number of characters to read total.) This char array can then be turned into a string, as the example shows.

The TextReader class has a few other methods that you may find valuable, so if you really want to go this route, take a look at what other methods it has.

When we're done, we call the Close method to make sure that we are no longer connected to the file.

# Binary Files

Instead of writing a text-based file, another choice is to write a binary file. In binary format, you won't be able to open the file in a simple text editor and make sense of it.

Binary files have a couple of advantages. First, binary files usually take up less space than text-based files. Second, the data is "encrypted" to some extent. (I'm using that term very loosely here, since this isn't true encryption.) Since it isn't text, people can't just open it and read it. It sort of protects your data.

# Writing the File

You'll see that this is very similar to the text-based version in the previous section. The code to write to a binary file is the same, with the exception of using a BinaryWriter instead of a StreamWriter:

```
FileStream fileStream = File.OpenWrite(@"C:/Place/Full/Path/Here4.txt");
BinaryWriter writer = new BinaryWriter(fileStream);

writer.Write(3);
writer.Write("hello");

writer.Close();
```

Like before, we open a FileStream that's connected to the file we want with OpenWrite. This time though, we wrap it in a BinaryWriter instead of a TextWriter.

We then do as many Write calls as needed. When done, we call Close to release our file connection.

# Reading the File

Reading a binary file is actually quite a bit simpler to work with than the text-based version was.

```
FileStream fileStream = File.OpenRead(@"C:/Place/Full/Path/Here4.txt");
BinaryReader reader = new BinaryReader(fileStream);

int number = reader.ReadInt32();
string text = reader.ReadString();

reader.Close();
```

In this scenario, data is read in through BinaryReader's various ReadBlah methods (ReadInt32, ReadString, etc.). When done, we call Close to release our hold on the file.