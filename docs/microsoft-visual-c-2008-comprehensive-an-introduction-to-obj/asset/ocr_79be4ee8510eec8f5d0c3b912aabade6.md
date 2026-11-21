> In Chapter 7, you learned that the concise form of {get; set;} is new to C# 3.0. If you want to use the Employee class with an earlier version of C#, you must explicitly code implementations for the methods.

To store Employee data to a persistent storage device, you declare a FileStream object. For example:

```
FileStream outFile = new FileStream(FILENAME,
FileMode.Create, FileAccess.Write);
```

The object is then associated with a StreamWriter object. For example:

```
StreamWriter writer = new StreamWriter(outFile);
```

After the outFile is associated with the writer object, Employee data can be written to the writer object using the WriteLine() method. When you write Employee data to a file, the fields should be separated by a delimiter. A delimiter is a character used to specify the boundary between data items in text files. Without a delimiter, the process of separating and interpreting data fields on a storage device is more difficult. For example, suppose you define a delimiter as follows:

```
const string DELIM = ",";
```

> A comma is a commonly used delimiter, but a delimiter can be any character that is not needed as part of the data in a file. A file that contains comma-separated values is often called a CSV file. When commas are needed as part of the data, sometimes either the Tab character, the pipe character (|), or a comma within quotes is used as a delimiter.

Then, when you write data to a file, you can separate the fields with a comma using a statement such as the following:

```
writer.WriteLine(emp.EmpNum + DELIM + emp.Name + DELIM + emp.Salary);
```

> Because WriteLine() is used for writing data to the file, the carriage return becomes the record delimiter.

> A block of text within a string that represents an entity or field is a token.

Figure 13-11 contains a complete program that opens a file and continuously prompts the user for Employee data. When all three fields have been entered for an employee, the fields are written to the file, separated by commas. When the user enters the sentinel value 999 for an Employee ID number, the data entry loop ends and the file is closed. Figure 13-12 shows a typical execution and Figure 13-13 shows the contents of the sequential data file that is created.