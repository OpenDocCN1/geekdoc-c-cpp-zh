If the value of recordIn is null, then no more data exists in the file. Therefore, a loop that begins while(recordIn != null) can be used to control the data entry loop.

After a record (line of data) is read in, the Split() method can be used to separate the data fields into an array of strings. The Split() method is a member of the String class; it takes a character parameter and separates a string into substrings at each occurrence of the character delimiter. For example, the following code splits recordIn into the fields array at each DELIM occurrence. Then the three array elements can be stored as an int, string, and double, respectively.

```
string[] fields;
fields = recordIn.Split(DELIM);
emp.EmpNum = Convert.ToInt32(fields[0]);
emp.Name = fields[1];
emp.Salary = Convert.ToDouble(fields[2]);
```

Figure 14-14 contains a complete ReadSequentialFile application that uses the data file created in Figure 14-12. The records stored in the EmployeeData.txt file are read in one at a time, split into their Employee record components, and displayed. Figure 14-15 shows the output.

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
      Console.WriteLine("\nf0,-5}{1,-12}{2,8}\n",
         "Num", "Name", "Salary");
      recordIn = reader.ReadLine();
      while(recordIn != null)
      {
         fields = recordIn.Split(DELIM);
         emp.EmpNum = Convert.ToInt32(fields[0]);
```

Figure 14-14 ReadSequentialFile program (continues)