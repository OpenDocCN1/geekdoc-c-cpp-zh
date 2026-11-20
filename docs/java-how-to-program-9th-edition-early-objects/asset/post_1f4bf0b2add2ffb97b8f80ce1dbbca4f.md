
## Files, Streams and Object Serialization

![](img/7bdfb16b216e105fe58410de9f72b932_756_0.png)

> > I can only assume that a "Do Not Fold, Spindle or Mutilate" document is filed in a "Do Not File" file.
> > — Senator Frank Church
> > Permanent Subcommittee on Investigations
> > Hearing 1975
> 
> Consciousness ... does not appear to itself chopped up in bits ... A "river" or a "stream" are the metaphors by which it is most naturally described.
> > — William James

## Objectives

- To create, read, write and update files.
- To retrieve information about files and directories.
- The Java input/output stream class hierarchy.
- The differences between text files and binary files.
- To use classes Scanner and Formatter to process text files.
- To use classes FileInputStream and FileOutputStream to read from and write to files.
- To use classes ObjectInputStream and ObjectOutputStream to read objects from and write objects to files.
- To use a JFileChooser dialog.

| 17.1 Introduction | 17.5.1 Creating a Sequential-Access File |
| --- | --- |
| 17.2 Files and Streams | Using Object Serialization |
| 17.3 Class File | 17.5.2 Reading and Deserializing Data from a Sequential-Access File |
| 17.4 Sequential-Access Text Files | 17.6 Additional java.io Classes |
| 17.4.1 Creating a Sequential-Access Text File | 17.6.1 Interfaces and Classes for Byte-Based Input and Output |
| 17.4.2 Reading Data from a Sequential-Access Text File | 17.6.2 Interfaces and Classes for Character-Based Input and Output |
| 17.4.3 Case Study: A Credit-Inquiry Program | 17.8 Opening Files with JFileChooser |
| 17.4.4 Updating Sequential-Access Files | 17.8 Wrap-Up |
| 17.5 Object Serialization | |

Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises | Making a Difference

## 17.1 Introduction

Data stored in variables and arrays is temporary—it’s lost when a local variable goes out of scope or when the program terminates. For long-term retention of data, even after the programs that create the data terminate, computers use files. You use files every day for tasks such as writing a document or creating a spreadsheet. Computers store files on secondary storage devices such as hard disks, optical disks, flash drives and magnetic tapes. Data maintained in files is persistent data—it exists beyond the duration of program execution. In this chapter, we explain how Java programs create, update and process files. We begin with a discussion of Java’s architecture for handling files programmatically. Next we explain that data can be stored in text files and binary files—and we cover the differences between them. We demonstrate retrieving information about files and directories using class File, then devote several sections to the different mechanisms for writing data to and reading data from files. We show how to create and manipulate sequential-access text files. Working with text files allows you to quickly and easily start manipulating files. As you’ll learn, however, it’s difficult to read data from text files back into object form. Fortunately, many object-oriented languages (including Java) provide ways to write objects to and read objects from files (known as object serialization and deserialization). To demonstrate this, we recreate some of our sequential-access programs that used text files, this time by storing objects in binary files.

## 17.2 Files and Streams

Java views each file as a sequential stream of bytes (Fig. 17.1). Every operating system provides a mechanism to determine the end of a file, such as an end-of-file marker or a count of the total bytes in the file that’s recorded in a system-maintained administrative data structure. A Java program processing a stream of bytes simply receives an indication from the operating system when it reaches the end of the stream—the program does not need to know how the underlying platform represents files or streams. In some cases, the end-of-file indication occurs as an exception. In other cases, the indication is a return value from a method invoked on a stream-processing object.

1. The techniques shown in this chapter are based on Java SE 6. Java SE 7 introduces new file-system APIs for interacting with files and directories. On the book’s Companion Website (accessible via www.pearsonhighered.com/deitel/) we posted a version of this chapter. Implemented using these Java SE 7 APIs.

![](img/7bdfb16b216e105fe58410de9f72b932_758_0.png)

### Fig. 17.1 | Java's view of a file of n bytes.

## Byte-Based and Character-Based Streams

File streams can be used to input and output data as bytes or characters. Byte-based streams input and output data in its binary format. Character-based streams input and output data as a sequence of characters. If the value 5 were being stored using a byte-based stream, it would be stored in the binary format 5, or 101. If the value 5 were being stored using a character-based stream, it would be stored in the binary format of the character 5, or 00000000 00110101 (this is the binary representation for the numeric value 53, which indicates the Unicode® character 5). The difference between the two forms is that the numeric value can be used as an integer in calculations, whereas the character 5 is simply a character that can be used in a string of text, as in “Sarah Miller is 15 years old.” Files that are created using byte-based streams are referred to as binary files, while files created using character-based streams are referred to as text files. Text files can be read by text editors, while binary files are read by programs that understand the file’s specific content and its ordering.

## Standard Input, Standard Output and Standard Error Streams

A Java program opens a file by creating an object and associating a stream of bytes or characters with it. The object’s constructor interacts with the operating system to open the file. Java can also associate streams with different devices. When a Java program begins executing, in fact, it creates three stream objects that are associated with devices—System.in, System.out and System.err. (The standard input stream object normally enables a program to input bytes from the keyboard; object System.out (the standard output stream object) normally enables a program to output character data to the screen; and object System.err (the standard error stream object) normally enables a program to output character-based error messages to the screen. Each stream can be redirected. For System.in, this capability enables the program to read bytes from a different source. For System.out and System.err, it enables the output to be sent to a different location, such as a file on disk. Class System provides methods setIn, setOut and setErr to redirect the standard input, output and error streams, respectively.

## The java.io Package

Java programs perform file processing by using classes from package java.io. This package includes definitions for stream classes, such as FileInputStream (for byte-based input from a file), FileOutputStream (for byte-based output to a file), FileReader (for character-based input from a file) and FileWriter (for character-based output to a file), which inherit from classes InputStream, OutputStream, Reader and Writer, respectively. Thus, the methods of these stream classes can also be applied to file streams.

Java contains classes that enable you to perform input and output of objects or variables of primitive data types. The data will still be stored as bytes or characters behind the scenes, allowing you to read or write data in the form of ints, Strings, or other types without having to worry about the details of converting such values to byte format. To perform such input and output, objects of classes ObjectInputStream and ObjectOutputStream can be used together with the byte-based file stream classes FileInputStream and FileOutputStream (these classes will be discussed in more detail shortly). The complete hierarchy of types in package java.io can be viewed in the online documentation at

download.oracle.com/javase/6/docs/api/java/io/package-tree.html

As you can see in the hierarchy, Java offers many classes for performing input/output operations. We use several of these classes in this chapter to implement file-processing programs that create and manipulate sequential-access files. In Chapter 27, we use stream classes extensively to implement networking applications.

In addition to the java.io classes, character-based input and output can be performed with classes Scanner and Formatter. Class Scanner is used extensively to input data from the keyboard—it can also read data from a file. Class Formatter enables formatted data to be output to any text-based stream in a manner similar to method System.out.printf. Appendix G presents the details of formatted output with printf. All these features can be used to format text files as well.

## 17.3 Class File

This section presents class File, which is useful for retrieving information about files or directories from disk. Objects of class File do not open files or provide any file-processing capabilities. However, File objects are used frequently with objects of other java.io classes to specify files or directories to manipulate.

### Creating File Objects

Class File provides four constructors. The one with a String argument specifies the name of a file or directory to associate with the File object. The name can contain path information as well as a file or directory name. A file or directory’s path specifies its location on disk. The path includes some or all of the directories leading to the file or directory. An absolute path contains all the directories, starting with the root directory, that lead to a specific file or directory. Every file or directory on a particular disk drive has the same root directory in its path. A relative path normally starts from the directory in which the application began executing and is therefore “relative” to the current directory. The constructor with two String arguments specifies an absolute or relative path as the first argument and the file or directory to associate with the File object as the second argument. The constructor with File and String arguments uses an existing File object that specifies the parent directory of the file or directory specified by the String argument. The fourth constructor uses a URI object to locate the file. A Uniform Resource Identifier (URI) is a more general form of the Uniform Resource Locators (URLs) that are used to locate websites. For example, http://www.deitel.com/ is the URL for the Deitel & Associates website. URLs for locating files vary across operating systems. On Windows platforms, the URI

file:///C:/data.txt
