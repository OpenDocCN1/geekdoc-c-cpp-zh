PipedReader and class PipedWriter implement piped-character streams for transferring data between threads. Class StringReader and StringWriter read characters from and write characters to Strings, respectively. A PrintWriter writes characters to a stream.

# 15.8 Wrap-Up

In this chapter, you learned how to manipulate persistent data. We compared byte-based and character-based streams, and introduced several classes from packages java.io and java.nio.file. You used classes Files and Paths and interfaces Path and DirectoryStream to retrieve information about files and directories. You used sequential file processing to manipulate records that are stored in order by the record-key field. You used XML serialization to store and retrieve entire objects. The chapter concluded with a small example of using a JFileChooser dialog to allow users to easily select files from a GUI. The next chapter discusses Java's classes for manipulating collections of data—such as class ArrayList, which we introduced in Section 7.16.

# Summary

# Section 15.1 Introduction

+   - Computers use files for long-term retention of large amounts of persistent data (p. 665), even after the programs that created the data terminate.
+   - Computers store files on secondary storage devices (p. 665), such as solid-state drives.

# Section 15.2 Files and Streams

+   - Java views each file as a sequential stream of bytes (p. 665).
+   - Every operating system provides a mechanism to determine the end of a file, such as an end-of-file marker (p. 665) or a count of the total bytes in the file.
+   - Byte-based streams (p. 666) represent data in binary format.
+   - Character-based streams (p. 666) represent data as sequences of characters.
+   - Files created using byte-based streams are binary files (p. 666). Files created using character-based streams are text files (p. 666). Text files can be read by text editors, whereas binary files are read by a program that converts the data to a human-readable format.
+   - Java also can associate streams with different devices. Three stream objects are associated with devices when a Java program begins executing—System.in, System.out and System.err.

# Section 15.3 Using NIO Classes and Interfaces to Get File and Directory Information

+   - A Path (p. 667) represents the location of a file or directory. Path objects do not open files or provide any file-processing capabilities.
+   - Class Paths (p. 667) is used to get a Path object representing a file or directory location.
+   - Class Files (p. 667) provides static methods for common file and directory manipulations, including methods for copying files; creating and deleting files and directories; getting information about files and directories; reading the contents of files; getting objects that allow you to manipulate the contents of files and directories; and more.
+   - A DirectoryStream (p. 667) enables a program to iterate through the contents of a directory.