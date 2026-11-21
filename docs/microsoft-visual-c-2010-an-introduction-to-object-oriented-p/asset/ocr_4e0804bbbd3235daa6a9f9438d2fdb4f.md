The classes XmlTextReader and XmlTextWriter exist for working with XML files. XML is an abbreviation of eXtensible Markup Language, which is a standard for exchanging data over the Internet.

# Understanding Streams

+   1. When a file is opened in C#, an object is created and a stream is associated with that object.
+   2. Most streams flow in only one direction; each stream is either an input or output stream.
+   3. You can open one stream at a time within a C# application.

The false statement is #3. You might open several streams at once within an application.

# Writing to and Reading From a Sequential Access Text File

Although people think of data files as consisting of records that contain fields, C# uses files only as streams of bytes. Therefore, when you write a program to store a data file, or write a program to retrieve data from an already-created file, you must dictate the form in which the program will handle the file. Additionally, whether you are writing data to a file or reading data from one, you create a FileStream object.

# Writing Data to a Sequential Access Text File

For example, suppose you want to store Employee data in a file. Assume an Employee contains an ID number, a name, and a salary. You could write stand-alone data for each of the three types to a file, or you could create an Employee class that is similar to many you have seen throughout this book. Figure 14-10 shows a typical Employee class that contains three fields and properties for each.