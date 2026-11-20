
Like a File object, a Path object represents a file that may or may not actually exist on the hard drive. You can test to see whether a file exists like this:

```java
Path p = Paths.get(path);
if (p.exists())
{
    System.out.println
    ("The input file does not exist!");
}
```

To create a new file, use the createFile method, like this:

```java
Path p = Paths.get("c:\\test.txt");
try
{
    p.createFile();
    System.out.println ("File created!");
}
catch (Exception e)
{
    System.out.println ("Error: " + e.getMessage());
}
```

Note that the createFile method throws an exception if the file couldn't be created. The getMessage method of this exception returns a message that explains why the file couldn't be created.

## Getting the contents of a directory

One of the weaknesses of the File class is that it doesn't deal well with large directories. In particular, methods such as listFiles that allow you to access the contents of a directory return an array of File objects. That's fine if the directory contains a few dozen or even a few hundred files, but what if the directory contains thousands or tens of thousands of files? In short, the File class is not scalable.

The Path class remedies this deficiency by letting you access the contents of a directory via a stream object defined by DirectoryStream. I say more about working with streams in Book VIII, Chapter 2, but for now, suffice it to say that a stream provides a simple way to access a large number of data items one at a time. You can retrieve the items in a directory stream easily by using an enhanced for statement, as in this example:

```java
Path c = Paths.get("C:\\");
try
{
    DirectoryStream<Path> stream =
    c.newDirectoryStream();
    for (Path entry: stream)
    {
        System.out.println(entry.toString());
    }
}
catch (Exception e)
{
    System.out.println("Error: " + e.getMessage());
}
```

This example displays a listing of the contents of the C:\ directory, much as typing DIR C:\ at a command prompt would.

You could change the preceding example to list just the text files (files with the extension `.txt`) by changing the first statement after the `try` statement to this:

```java
DirectoryStream<Path> stream =
c.newDirectoryStream("*.txt");
```

## Using a File Visitor to Walk a File Tree

In the section “Getting the contents of a directory,” earlier in this chapter, I mention that processing subdirectories of a main directory by using the File class requires fancy recursive programming. With Java 1.7 (and later versions), you can use a new feature that does the difficult recursive part of the programming for you. It does this by walking the file tree — visiting every file in the tree and calling one or more methods defined by a special class you create, called a file visitor. Here are the basic details of how this magic works:

- 1. Create a file-visitor class, which is extended from `FileVisitor` or, more often, `SimpleFileVisitor`.

The `SimpleFileVisitor` class defines several methods that are called for every file in the file tree, as shown in Table 1-5.

| Method | Description |
| :--- | :--- |
| FileVisitResult visitFile(T file, BasicFileAttributes attr) | Called once for every file in the file tree. |
| FileVisitResult visitFileFailed(T file, IOException e) | Called if the file couldn’t be accessed. |
| FileVisitResult preVisitDirectory(T dir) | Called once for every directory in the file tree. This method is called before any of the files in the directory are visited. |
| FileVisitResult preVisitDirectory(T dir, IOException e) | Called once for every directory in the file tree that couldn’t be accessed. |
| FileVisitResult postVisitDirectory(T dir) | Called once for every directory in the file tree. This method is called after all the files in the directory are visited. |

- 2. In the file visitor, override one or more methods that are defined by the SimpleFileVisitor class.

These methods are where you write the code that you want to execute for every file visited when the directory tree is walked. You always want to override at least three of the methods listed in Table 1-5:

- visitFile, which is called for every file in the file tree
- visitFileFailed, which is called for every file that can't be accessed (usually due to permissions issues)
- preVisitDirectoryFailed, which is called for every directory that couldn't be accessed

- 3. Create a Path object that indicates the starting point (that is, the root) of the file tree you want to walk.

If you want to visit all the files on your C: drive, for example, this path should point to C:\.

- 4. Call the walkFileTree method of the static Files class to process the files.

This method takes just two arguments: the Path object (which identifies the root of your file tree) and an instance of your file-visitor class.

Confusing enough? An example should clear things up. Listing 1-1 shows just about the simplest example of a file visitor I can come up with. This program lists all the files in C:\Windows\System32, including all its subfolders.

## Listing 1-1: Simple File Visitor

```java
import java.nio.file.*;
import java.io.*;
import java.nio.file.attribute.*;

public class FileVisitorDemo
{
  public static void main(String[] args)
  {
    Path start = Paths.get("c:\\Windows\\System32");
    MyFileVisitor visitor = new MyFileVisitor();
    try
    {
      Files.walkFileTree(start, visitor);
    }
    catch (Exception e)
    {
      System.out.println(e.getMessage());
    }
  }
  private static class MyFileVisitor extends SimpleFileVisitor <Path>
```

## Listing 1-1 (continued)

```java
public FileVisitResult visitFile(Path file,
   BasicFileAttributes attr) {
   System.out.println(file.toString());
   return FileVisitResult.CONTINUE;
}
public FileVisitResult visitFileFailed(Path file,
   BasicFileAttributes attr) {
   System.out.println(file.toString() + " COULD NOT ACCESS!");
   return FileVisitResult.CONTINUE;
}
public FileVisitResult preVisitDirectoryFailed
   (Path dir, IOException e) {
   System.out.println(dir.toString() + " COULD NOT ACCESS!");
   return FileVisitResult.CONTINUE;
}
}
```

Here are the highlights of how this program works:

- 9. Creates an instance of the Path class that starts the file tree at C:\\Windows\\System32. You could substitute any directory you want for this path.
- 10. Creates an instance of the MyFileVisitor class, which is defined later in the program (at line 21).
- 13. Walks the file tree, starting at the directory indicated by start, using the MyFileVisitor object created in line 10.
- 21. Defines the MyFileVisitor class, which extends the SimpleFileVisitor class. SimpleFileVisitor is a generic class, so you must specify a type. Usually you specify the Path type so that SimpleFileVisitor processes Path objects.
- 23. Overrides the visitFile method, which is called once for each file that is accessed as the file tree is walked. This method simply prints the name of the file to the console. In a more realistic program, you would perform some more significant action on the file, such as copying it or opening the file and reading its contents.
- 27. Produces the return value of the visitFile method, which is of type FileVisitResult. The most commonly returned value is CONTINUE, which indicates that the file-tree walker should continue processing files. Other options include TERMINATE, SKIP_SIBLINGS, and SKIP_SUBTREE.

- 30. Overrides the visitFileFailed method, which is called whenever a file can’t be accessed. In this program, the visitFileFailed method simply prints an error message.

- 36. Overrides the preVisitDirectoryFailed method, which is called whenever a directory can’t be accessed. Like the visitFileFailed method, the preVisitDirectoryFailed method simply prints an error message.

## Chapter 2: Working with File Streams

### In This Chapter

- Knowing your Java streams
- Reading and writing text streams
- Reading and writing binary streams

I/O, I/O, it’s off to work I go.

Or so goes the classic song, which pretty much sums up the whole purpose of computers. Without I/O (input/output), computers — and the programs that run on them — would be worthless.

Imagining any useful computer program that doesn’t do some form of I/O is hard. Even the very first program presented in this book — the classic Hello, World! program — does I/O; it displays a simple message onscreen.

In this chapter, you find out about Java’s most fundamental technique for getting data into and out of programs: streams. You’ve been working with streams all along in this book. When you use the System.out.print or System.out.println method to display text on the console, you’re actually sending data to an output stream, and when you use a Scanner object to get data from System.in, you’re reading data from an input stream.

In this chapter, you build on what you already know about stream I/O and see how it can be used to read and write data to hard-drive files.

### Understanding Streams

A stream is simply a flow of characters to and from a program. The other end of the stream can be anything that can accept or generate a stream of characters, including a console window, a printer, a file on a disk drive, or even another program.

Streams have no idea of the structure or meaning of your data; a stream is just a sequence of characters. In later chapters of Book VIII, you find out how to work with data at a higher level by using databases and XML.
