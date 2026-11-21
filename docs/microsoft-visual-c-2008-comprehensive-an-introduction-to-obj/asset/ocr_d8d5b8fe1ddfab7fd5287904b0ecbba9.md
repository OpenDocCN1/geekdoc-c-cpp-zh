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