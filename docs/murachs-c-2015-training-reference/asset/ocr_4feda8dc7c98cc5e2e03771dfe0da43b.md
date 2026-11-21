# A text file displayed in a text editor

![](bbox=[0.15, 0.1, 0.745, 0.185])

# A binary file displayed in a text editor

![](bbox=[0.15, 0.225, 0.745, 0.295])

# Two types of files

| Type | Description |
| --- | --- |
| Text | A file that contains text (string) characters. The fields in each record are typically delimited by special characters like tab or pipe characters, and the records are typically delimited by new line characters. |
| Binary | A file that can contain a variety of data types. |

# Two types of streams

| Stream | Description |
| --- | --- |
| Text | Used to transfer text data. |
| Binary | Used to transfer binary data. |

# System.IO classes used to work with files and streams

| Class | Description |
| --- | --- |
| FileStream | Provides access to input and output files. |
| StreamReader | Used to read a stream of characters. |
| StreamWriter | Used to write a stream of characters. |
| BinaryReader | Used to read a stream of binary data. |
| BinaryWriter | Used to write a stream of binary data. |

# Description

+   - An input file is a file that is read by a program; an output file is a file that is written by a program. Input and output operations are often referred to as I/O operations or file I/O.
+   - A stream is the flow of data from one location to another. To write data, you use an output stream. To read data, you use an input stream. A single stream can also be used for both input and output.
+   - To read and write text files, you use text streams. To read and write binary files, you use binary streams.