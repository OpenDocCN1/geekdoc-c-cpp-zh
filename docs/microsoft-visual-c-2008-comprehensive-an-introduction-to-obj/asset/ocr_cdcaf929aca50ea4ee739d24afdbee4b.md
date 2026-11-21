Figure 13-19 shows a program that writes Employee class objects to a file and later reads them in. After the FileStream is declared for an output file, a BinaryFormatter is declared in the first shaded statement. The user enters an ID number, name, and salary for an Employee, and the completed object is written to a file in the second shaded statement. When the user enters 999, the output file is closed.

```
using System;
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;
using System.Runtime.Serialization;
public class SerializableDemonstration
{
    public static void Main()
    {
        const int END = 999;
        const string FILENAME = "Data.ser";
        Employee emp = new Employee();
        FileStream outFile = new FileStream(FILENAME,
           FileMode.Create, FileAccess.Write);
        BinaryFormatter bFormatter = new BinaryFormatter();
        Console.Write("Enter employee number or " + END +
           " to quit ");
        emp.EmpNum = Convert.ToInt32(Console.ReadLine());
        while(emp.EmpNum != END)
        {
           Console.Write("Enter last name ");
           emp.Name = Console.ReadLine();
           Console.Write("Enter salary ");
           emp.Salary = Convert.ToDouble(Console.ReadLine());
           bFormatter.Serialize(outFile, emp);
           Console.Write("Enter employee number or " + END +
              " to quit ");
           emp.EmpNum = Convert.ToInt32(Console.ReadLine());
        }
        outFile.Close();
        FileStream inFile = new FileStream(FILENAME,
           FileMode.Open, FileAccess.Read);
        Console.WriteLine("\n\n0,-5\t{1,-12}\t{2,8}\n",
           "Num", "Name", "Salary");
        while(inFile.Position < inFile.Length)
        {
           emp = (Employee)bFormatter.Deserialize(inFile);
           Console.WriteLine("{0,-5}\t{1,-12}\t{2,8}",
              emp.EmpNum, emp.Name, emp.Salary.ToString("C"));
        }
        inFile.Close();
    }
}
```