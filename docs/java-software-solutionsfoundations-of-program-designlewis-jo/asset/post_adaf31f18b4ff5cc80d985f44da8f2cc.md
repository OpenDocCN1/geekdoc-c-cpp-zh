
## 11.6 I/O Exceptions

Processing input and output is a task that often produces unforeseeable situations, leading to exceptions being thrown. Let's explore some I/O issues and the problems that may arise.

A stream is an ordered sequence of bytes. The term stream comes from the analogy that as we read and write information, the data flows from a source to a destination (or sink) as water flows down a stream. The source of the information is like a spring filling the stream, and the destination is like a cave into which the stream flows.

> **KEY CONCEPT**
> A stream is a sequential sequence of bytes; it can be used as a source of input or a destination for output.

In a program, we treat a stream as either an input stream, from which we read information, or as an output stream, to which we write information. That is, a program serves either as the spring filling the stream or as the cave receiving the stream. A program can deal with multiple input and output streams at one time. A particular store of data, such as a file, can serve either as an input stream or as an output stream to a program, but it generally cannot be both at the same time.

There are three streams that are referred to as the standard I/O streams. They are listed in Figure 11.2. The System class contains three object reference variables (in, out, and err) that represent the three standard I/O streams. These references are declared as both public and static, which allows them to be accessed directly through the System class.

> **KEY CONCEPT**
> Three public reference variables in the System class represent the standard I/O streams.

We've been using the standard output stream, with calls to System.out.println for instance, in examples throughout this book. We've also used the standard input stream to create a Scanner object when we want to process input read interactively from the user. The Scanner class manages the input read from the standard input stream in various ways that makes our programming tasks easier. It also processes various I/O exceptions internally, creating an InputMismatchException when needed.

The standard I/O streams, by default, represent particular I/O devices. System.in typically represents keyboard input, whereas System.out and System.err typi-

| Standard I/O Stream | Description |
|---|---|
| System.in | Standard input stream. |
| System.out | Standard output stream. |
| System.err | Standard error stream (output for error messages) |

cally represent a particular window on the monitor screen. The System.out and System.err streams write output to the same window by default (usually the one in which the program was executed), though they could be set up to write to different places. The System.err stream is usually where error messages are sent.

In addition to the standard input streams, the java.io package of the Java standard class library provides many classes that let us define streams with particular characteristics. Some of the classes deal with files, others with memory, and others with strings. Some classes assume that the data they handle consists of characters, whereas others assume the data consists of raw bytes of binary information. Some classes provide the means to manipulate the data in the stream in some way, such as buffering the information or numbering it. By combining classes in appropriate ways, we can create objects that represent a stream of information that has the exact characteristics we want for a particular situation.

> **KEY CONCEPT**
> The Java class library contains many classes for defining I/O streams with various characteristics.

The broad topic of Java I/O, along with the sheer number of classes in the java.io package, prohibits us from covering it in detail in this book. Our focus for the moment is on I/O exceptions.

Many operations performed by I/O classes can potentially throw an IOException. The IOException class is the parent of several exception classes that represent problems when trying to perform I/O.

An IOException is a checked exception. As described earlier in this chapter, that means that either the exception must be caught, or all methods that propagate it must list it in a throws clause of the method header.

Because I/O often deals with external resources, many problems can arise in programs that attempt to perform I/O operations. For example, a file from which we want to read might not exist; when we attempt to open the file, an exception will be thrown, because that file can't be found. In general, we should try to design programs to be as robust as possible when dealing with potential problems.

We've seen in previous examples how we can use the Scanner class to read and process input read from a text file. Now let's explore an example that writes data to a text output file. Writing output to a text file requires simply that we use the appropriate classes to create the output stream, then call the appropriate methods to write the data.

Suppose we want to test a program we are writing, but don't have the real data available. We could write a program that generates a test data file that contains random values. The program shown in Listing 11.7 generates a file that contains random integer values within a particular range. It also writes one line of standard output, confirming that the data file has been written.

### LISTING 11.7

```java
//***********************************************************************
// TestData.java       Author: Lewis/Loftus
//
// Demonstrates I/O exceptions and the use of a character file
// output stream.
//***********************************************************************

import java.util.Random;
import java.io.*;

public class TestData
{
   //--------------------------------------------------------------
   //  Creates a file of test data that consists of ten lines each
   //  containing ten integer values in the range 10 to 99.
   //--------------------------------------------------------------
   public static void main (String[] args) throws IOException
   {
      final int MAX = 10;

      int value;
      String file = "test.dat";

      Random rand = new Random();

      FileWriter fw = new FileWriter (file);
      BufferedWriter bw = new BufferedWriter (fw);
      PrintWriter outFile = new PrintWriter (bw);

      for (int line=1; line <= MAX; line++)
      {
         for (int num=1; num <= MAX; num++)
         {
            value = rand.nextInt (90) + 10;
            outFile.print (value + " ");
         }
         outFile.println ();
      }
      outFile.close();
      System.out.println("Output file has been created: " + file);
   }
}
```

### OUTPUT

Output file has been created: test.dat

```
85 90 93 15 82 79 52 71 70 98
74 57 41 66 22 16 67 65 24 84
86 61 91 79 18 81 64 41 68 81
98 47 28 40 69 10 85 82 64 41
23 61 27 10 59 89 88 26 24 76
33 89 73 36 54 91 42 73 95 58
19 41 18 14 63 80 96 30 17 28
24 37 40 64 94 23 98 10 78 50
89 28 64 54 59 23 61 15 80 88
51 28 44 48 73 21 41 52 35 38
```

The FileWriter class represents a text output file, but has minimal method support for manipulating data. The PrintWriter class provides print and println methods similar to the standard I/O PrintStream class.

The data that is contained in the file test.dat after the TestData program is run might look like this:

Although we do not need to do so for the program to work, we have added a layer in the file stream configuration to include a BufferedWriter. This addition simply gives the output stream buffering capabilities, which makes the processing more efficient. While buffering is not crucial in this situation, it is usually a good idea when writing text files.

Note that in the TestData program, we have eliminated explicit exception handling. That is, if something goes wrong, we simply allow the program to terminate instead of specifically catching and handling the problem. Because all I/OExceptions are checked exceptions, we must include the throws clause on the method header to indicate that they may be thrown. For each program, we must carefully consider how best to handle the exceptions that may be thrown. This requirement is especially important when dealing with I/O, which is fraught with potential problems that cannot always be foreseen.
