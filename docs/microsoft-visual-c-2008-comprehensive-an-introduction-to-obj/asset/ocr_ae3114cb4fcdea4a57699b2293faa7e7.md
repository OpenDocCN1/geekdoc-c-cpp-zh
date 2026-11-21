# CHAPTER THIRTEEN

The program in Figure 13-16 is intended to demonstrate using the Seek() method. In a business setting, you might prefer not to leave a file open in one application if other users might be waiting for it. As an alternative, you could load all the records into an array and then search the array for desired records.

When you seek beyond the length of the file, you do not cause an error. Instead, the file size grows. In Microsoft Windows NT and later, any data added to the end of a file is set to zero. In Microsoft Windows 98 or earlier, any data added to the end of the file is not set to zero. This means that previously deleted data might become visible to the stream.

+   ### TWO TRUTHS AND A LIE: SEARCHING A SEQUENTIAL FILE
+   1. When you read data from a sequential file, the program starts at the beginning of the file and reads each record in turn until all the records have been read.
+   2. When you read from a sequential file, its file position pointer holds the number of the record to be read.
+   3. To reread a file, you can close it and reopen it, or you can reposition the file pointer to the beginning of the file.
+   
+   The false statement is #2. When you read from a sequential file, its file position pointer holds the byte number of the next record to be read.

# UNDERSTANDING SERIALIZATION AND DESERIALIZATION

Writing to a text file allows you to store data for later use. However, there are two disadvantages to writing to a text file:

+   » Data in a text file is easily readable in a text editor such as Notepad. Although this feature is useful to developers when they test programs, it is not a very secure way to store data.
+   » When a record in a data file contains many fields, it is cumbersome to convert each field to text and combine the fields with delimiters before storing the record on a disk. Similarly, when you read a text file, it is somewhat unwieldy to eliminate the delimiters, split the text into tokens, and convert each token to the proper data type. It would be more convenient to write an entire object to a file at once.

C# provides a technique called serialization that can be used for writing objects to and reading objects from data files. Serialization is the process of converting objects into streams of bytes. Deserialization is the reverse process; it converts streams of bytes back into objects.

To create a class that can be serialized, you mark it with the [Serializable] attribute, as shown in the shaded statement in Figure 13-18. The Employee class in the figure is identical to the one in Figure 13-10 except for the [Serializable] attribute.

In a class marked with the [Serializable] attribute, every instance variable must also be serializable. By default, all C# simple data types are serializable, including strings. However, if your class contains fields that are more complex data types, you must check the declaration of those classes to ensure they are serializable. By default, array objects are serializable.