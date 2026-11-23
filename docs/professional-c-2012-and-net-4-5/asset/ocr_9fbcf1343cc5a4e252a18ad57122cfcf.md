Note that these tables list the main properties and methods; they are not intended to be exhaustive.

NOTE The preceding tables do not list most of the properties or methods that allow you to write to or read the data in files. This is actually done using stream objects, which are covered later in this chapter: FileInfo also implements a number of methods, Open, OpenRead, OpenText, OpenWrite, Create, and CreateText, that return stream objects for this purpose.

Interestingly, the creation time, last access time, and last write time are all writable:

```
// Display the creation time of a file.
// then changes it and displays it again
FileInfo test = new FileInfo(@"C:\MyFile.txt");
Console.WriteLine(test.Exists.ToString());
Console.WriteLine(test.CreationTime.ToString());
test.CreationTime = new DateTime(2010, 1, 1, 7, 30, 0);
Console.WriteLine(test.CreationTime.ToString());
```

Running this application produces results similar to the following:

```
True
2/5/2009 2:59:32 PM
1/1/2010 7:30:00 AM
```

Being able to manually modify these properties might seem strange at first, but it can be quite useful. For example, if you have a program that effectively modifies a file by simply reading it in, deleting it, and creating a new file with the new contents, you would probably want to modify the creation date to match the original creation date of the old file.

# The Path Class

The Path class is not a class that you would instantiate. Rather, it exposes some static methods that make operations on pathnames easier. For example, suppose that you want to display the full pathname for a file, ReadMe.txt, in the folder C:\My Documents. You could find the path to the file using the following code:

```
Console.WriteLine(Path.Combine(@"C:\My Documents", "ReadMe.txt"));
```

Using the Path class is a lot easier than using separation symbols manually, especially because the Path class is aware of different formats for pathnames on different operating systems. At the time of this writing, Windows is the only operating system supported by .NET. However, if .NET is ported to UNIX, Path would be able to cope with UNIX paths, in which case /, rather than \, would be used as a separator in pathnames. Path.Combine is the method of this class that you are likely to use most often, but Path also implements other methods that supply information about the path or the required format for it.

Some of the static fields available to the Path class include those in the following table:

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| AltDirectorySeparatorChar | Provides a platform-agnostic way to specify an alternative character to separate directory levels. In Windows, a / symbol is used, whereas in UNIX, a \ symbol is used. |
| DirectorySeparatorChar | Provides a platform-agnostic way to specify a character to separate directory levels. In Windows, a / symbol is used, whereas in UNIX, a \ symbol is used. |