```
// Fig. 17.19: ReadSequentialFileTest.java
// Testing class ReadSequentialFile.
public class ReadSequentialFileTest
{
   public static void main( String[] args )
   {
      ReadSequentialFile application = new ReadSequentialFile();
      application.openFile();
      application.readRecords();
      application.closeFile();
   } // end main
} // end class ReadSequentialFileTest
```

| Account | First Name | Last Name | Balance |
|---|---|---|---|
| 100 | Bob | Jones | 24.98 |
| 200 | Steve | Doe | -345.67 |
| 300 | Pam | White | 0.00 |
| 400 | Sam | Stone | -42.16 |
| 500 | Sue | Rich | 224.62 |

Fig. 17.19 | Testing class ReadSequentialFile.

# 17.6 Additional java.io Classes

This section overviews additional interfaces and classes (from package java.io) for byte-based input and output streams and character-based input and output streams.

# 17.6.1 Interfaces and Classes for Byte-Based Input and Output

InputStream and OutputStream are abstract classes that declare methods for performing byte-based input and output, respectively. We used various concrete subclasses FileInputStream and OutputStream to manipulate files in this chapter.

# Pipe Streams

Pipes are synchronized communication channels between threads. We discuss threads in Chapter 26. Java provides PipedOutputStream (a subclass of OutputStream) and PipedInputStream (a subclass of InputStream) to establish pipes between two threads in a program. One thread sends data to another by writing to a PipedOutputStream. The target thread reads information from the pipe via a PipedInputStream.

# Filter Streams

A FilterInputStream filters an InputStream, and a FilterOutputStream filters an OutputStream. Filtering means simply that the filter stream provides additional functionality, such as aggregating data bytes into meaningful primitive-type units. FilterInputStream and FilterOutputStream are typically extended, so some of their filtering capabilities are provided by their subclasses.

A PrintStream (a subclass of FilterOutputStream) performs text output to the specified stream. Actually, we’ve been using PrintStream output throughout the text to this point—System.out and System.err are PrintStream objects.