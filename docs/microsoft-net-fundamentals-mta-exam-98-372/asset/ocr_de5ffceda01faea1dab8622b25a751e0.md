```
{
    Console.WriteLine(reader.ReadInt32());
    Console.WriteLine(reader.ReadString());
    Console.WriteLine(reader.ReadSingle());
    Console.WriteLine(reader.ReadBoolean());
}
}
```

+   3. Add the following using directive to your code:
+      using System.IO;
+   4. Click Project > Set as StartUp Project to set the project as the startup project.
+   5. Build and run the program (press Ctrl+F5) and then review the output in the console window.

This exercise writes four types of data to the binary file:

+   • An integer
+   • A string
+   • A floating point number
+   • A Boolean value

The order in which you read or write binary data is important. If you try to read a floating point number from a disk when the actual data stored is a string, you will get unexpected results.

The Write method of the BinaryWriter class provides several overrides to accommodate different data types. However, for BinaryReader (the return types are different for each read method), there are separate read methods, one for each data type.

The binary files contain binary data. You won't be able to read binary data using a plain text editor such as Notepad. Only programs that know how to decode the binary data will be able to read the binary files.

# Understanding XML Classes in the .NET Framework

XML (Extensible Markup Language) is a text-based format for representing structured data. As a business software developer, you must know how to work with XML because XML is widely used in applications that exchange information between organizations, Web site publishing, object serialization, remote procedure calls, and so on.

XML is a markup language developed by the World Wide Web Consortium (W3C). XML files contain data and metadata (information about the data stored). Data and metadata are stored in human readable format.

Similar to HTML (Hypertext Markup Language), XML uses tags to describe data. However, unlike HTML, the tags are not pre-defined. You can create your own tags depending on your application's need. For example, for storing a customer record, you can create tags such as Id, Name, Phone and so on.