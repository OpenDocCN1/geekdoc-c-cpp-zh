
using System;
using System.IO;
public class WriteSequentialFile
{
   public static void Main()
   {
      const int END = 999;
      const string DELIM = ",";
      const string FILENAME = "EmployeeData.txt";
      Employee emp = new Employee();
      FileStream outFile = new FileStream(FILENAME,
         FileMode.Create, FileAccess.Write);
      StreamWriter writer = new StreamWriter(outFile);
      Console.Write("Enter employee number or " + END + " to quit ");
      emp.EmpNum = Convert.ToInt32(Console.ReadLine());
      while(emp.EmpNum != END)
      {
         Console.Write("Enter last name ");
         emp.Name = Console.ReadLine();
         Console.Write("Enter salary ");
         emp.Salary = Convert.ToDouble(Console.ReadLine());
         writer.WriteLine(emp.EmpNum + DELIM + emp.Name +
            DELIM + emp.Salary);
         Console.Write("Enter next employee number or " +
            END + " to quit ");
         emp.EmpNum = Convert.ToInt32(Console.ReadLine());
      }
      writer.Close();
      outFile.Close();
   }
}

Figure 13-11 WriteSequentialFile class

In the WriteSequentialFile class, the delimiter is defined to be a string instead of a char to force the composed argument to WriteLine() to be a string. If the first data field sent to WriteLine() was a string, then DELIM could have been declared as a char.

In the WriteSequentialFile program in Figure 13-11, the constant END is defined to be 999 so it can be used to check for the sentinel value. You first learned to use named constants in Chapter 2. Defining a named constant instead of hard-coding the sentinel value in a program is good programming practice. The term magic number refers to the bad programming practice of hard-coding numbers (unnamed, literal constants) in code without explanation. In most cases, this makes programs harder to read, understand, and maintain.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_617_0.png)

Figure 13-12 Typical execution of WriteSequentialFile program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_617_1.png)

Figure 13-13 Contents of file created by WriteSequentialFile program

## TWO TRUTHS AND A LIE: WRITING TO A SEQUENTIAL ACCESS TEXT FILE

- 1. Although people think of data files as consisting of records that contain fields, C# uses files only as streams of bytes.
- 2. Data can be written to a StreamWriter object using the WriteLine() method.
- 3. A comma is the default C# delimiter.

The lies are statement 3. A delimiter is any character used to specifically bound the data between characters in text files. Although a comma is a commonly used comma delimiter

## READING FROM A SEQUENTIAL ACCESS TEXT FILE

A program that reads from a sequential access data file contains many similar components to one that writes to a file. For example, a FileStream object is created, as in a program that writes a file. However, the access must be FileAccess.Read (or ReadWrite), as in the following statement:

```
FileStream inFile = new FileStream(FILENAME,
   FileMode.Open, FileAccess.Read);
```

Then, as when data is being written, the FileStream object is associated with a StreamReader object, as in the following statement:

```
StreamReader reader = new StreamReader(inFile);
```

After the StreamReader has been defined, the ReadLine() method can be used to retrieve one line at a time from the data file. For example, the following statement gets one line of data from the file and stores it in a string named recordIn:

```
string recordIn = reader.ReadLine();
```

If the value of recordIn is null, then no more data exists in the file. Therefore, a loop that begins while (recordIn != null) can be used to control the data entry loop.

> Using ReadLine()
> Assuming that a carriage return is a line delimiter, is true, for example, if the records were created using WriteLine().

After a record (line of data) is read in, the Split() method can be used to separate the data fields into an array of strings. The Split() method takes a character parameter and separates a string into substrings at each occurrence of the character delimiter. For example, the following code splits recordIn into the fields array at each DELIM occurrence. Then the three array elements can be stored as an int, string, and double, respectively.

```
string[] fields;
fields = recordIn.Split(DELIM);
emp.EmpNum = Convert.ToInt32(fields[0]);
emp.Name = fields[1];
emp.Salary = Convert.ToDouble(fields[2]);
```

Figure 13-14 contains a complete ReadSequentialFile application that uses the data file created in Figure 13-12. The records stored in the EmployeeData.txt file are read in one at a time, split into their Employee record components, and displayed. Figure 13-15 shows the output.

```
using System;
using System.IO;
public class ReadSequentialFile
{
    public static void Main()
    {
        const char DELIM = ',';
        const string FILENAME = "EmployeeData.txt";
        Employee emp = new Employee();
        FileStream inFile = new FileStream(FILENAME,
        FileMode.Open, FileAccess.Read);
        StreamReader reader = new StreamReader(inFile);
        string recordIn;
        string[] fields;
        Console.WriteLine("{0,-5}{1,-12}{2,8}\n",
        "Num", "Name", "Salary");
        recordIn = reader.ReadLine();
        while(recordIn != null)
        {
            fields = recordIn.Split(DELIM);
            emp.EmpNum = Convert.ToInt32(fields[0]);
            emp.Name = fields[1];
            emp.Salary = Convert.ToDouble(fields[2]);
            Console.WriteLine("{0,-5}{1,-12}{2,8}",
            emp.EmpNum, emp.Name, emp.Salary.ToString("C"));
            recordIn = reader.ReadLine();
        }
        reader.Close();
        inFile.Close();
    }
}
```

Figure 13-14 ReadSequentialFile program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_619_0.png)

Figure 13-15 Output of ReadSequentialFile program

## TWO TRUTHS AND A LIE: READING FROM A SEQUENTIAL ACCESS TEXT FILE

- 1. In a program that reads from a sequential access data file, the access assigned to a FileStream object must be FileAccess.Read (or ReadWrite).
- 2. After the StreamReader has been defined, the WriteLine() method can be used to retrieve one line at a time from the data file.
- 3. The Split() method can be used to separate data fields into an array of strings based on the placement of the designated delimiter.

## SEARCHING A SEQUENTIAL FILE

When you read data from a sequential file, as in the ReadSequentialFile program in Figure 13-14, the program starts at the beginning of the file and reads each record in turn until all the records have been read. Subsequent records are read in order because a file’s file position pointer holds the byte number of the next byte to be read. For example, if each record in a file is 32 bytes long, then the file position pointer holds 0, 32, 64, and so on in sequence during the execution of the program.

Sometimes it is necessary to process a file multiple times from the beginning during a program’s execution. For example, suppose you want to continue to prompt a user for a minimum salary and then search through a file for Employees who make at least that salary.

You can compare the user's entered minimum with each salary in the data file and list those employees who meet the requirement. However, after one list is produced, the file pointer is at the end of the file and no more records can be read. To reread the file, you could close it and reopen it, but that requires unnecessary overhead. Instead, you can just reposition the file pointer using the Seek() method and the SeekOrigin enumeration. For example, the following statement repositions the pointer of a file named inFile to 0 bytes away from the Begin position of the file:

```
inFile.Seek(0, SeekOrigin.Begin);
```

Table 13-6 lists the values in the SeekOrigin enumeration that you can use.

| Member | Description |
| :--- | :--- |
| Begin | Specifies the beginning of a stream |
| Current | Specifies the current position of a stream |
| End | Specifies the end of a stream |

Figure 13-16 contains a program that repeatedly searches a file to produce lists of employees who meet a minimum salary requirement. The shaded portions of the program represent differences from the ReadSequentialFile application in Figure 13-14. In this program, each time the user enters a minimum salary that does not equal 999, the file position pointer is set to the beginning of the file, and then each record is read and compared to the minimum. Figure 13-17 shows a typical execution of the program.

```
using System;
using System.IO;
public class FindEmployees
{
    public static void Main()
    {
        const char DELIM = ',';
        const int END = 999;
        const string FILENAME = "EmployeeData.txt";
        Employee emp = new Employee();
        FileStream inFile = new FileStream(FILENAME,
        FileMode.Open, FileAccess.Read);
        StreamReader reader = new StreamReader(inFile);
        string recordIn;
        string[] fields;
        double minSalary;
```

Figure 13-16 FindEmployees program (continued)
