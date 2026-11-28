![](bbox=[0.69, 0.11, 0.93, 0.3])

# 29

# Reading and Writing Files

# In a Nutshell

+   - The `File` class is a key part to any file I/O.
+   - You can write out data to a file all in one go, using `File.WriteAllText` or `File.WriteAllLines`.
+   - You can read the full contents of a file all at once using `File.ReadAllText` or `File.ReadAllLines`.
+   - You can read/write a file a little at a time by getting a `FileStream` object from `File.OpenRead` or `OpenWrite`, and wrap that in a `TextReader`/`TextWriter` or `BinaryReader`/`BinaryWriter`.
+   - You need to ensure that unmanaged resources are cleaned up when using `FileStreams`.

Working with files is a very common task in programming. Reading from and writing to files is often called *file input and file output* respectively, or simply *file I/O*.

There is a collection of types that will make it very easy to work with files. In this chapter, we'll look at how to write to a file or read from a file all in one step. We'll then look at how to work with files doing a little reading or writing at a time, in both text and binary formats.

# The `File` Class

# Writing the File

There are two simple ways to write a bunch of stuff to a file all at once. These ways are defined in the `File` class, which is going to be the starting point for all of our file I/O.

To write a bunch of text to a file, we can use the `File` class's static `WriteAllText` method:

```
string informationToWrite = "Hello persistent file storage world!";
File.WriteAllText("C:/Place/Full/Path/Here.txt", informationToWrite); // Can also be a relative path.
```

Note that the `File` class is in the `System.IO` namespace which isn't included by default, so you'll have to add a *using* directive (`using System.IO;`) as we described back in Chapter 27.

Alternatively, we can take an array of **strings** and write them out to a file, with each item in the array placed on its own line in the file, using the `WriteAllLines` method: