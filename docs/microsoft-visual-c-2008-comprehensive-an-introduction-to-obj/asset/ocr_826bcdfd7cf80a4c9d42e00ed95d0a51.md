```
using System;
using System.IO;
public class FileStatistics
{
    public static void Main()
    {
        string fileName;
        Console.Write("Enter a filename ");
        fileName = Console.ReadLine();
        if(File.Exists(fileName))
        {
            Console.WriteLine("File exists");
            Console.WriteLine("File was created " +
            File.GetCreationTime(fileName));
            Console.WriteLine("File was last accessed " +
            File.GetLastAccessTime(fileName));
            Console.WriteLine("File was last written to " +
            File.GetLastWriteTime(fileName));
        }
        else
        {
            Console.WriteLine("File does not exist");
        }
    }
}
```

Figure 13-1 The FileStatistics program

> NOTE In the FileStatistics program (Figure 13-1), the file must be in the same directory as the program that is running.

![](bbox=[0.01, 0.62, 0.57, 0.82])

Figure 13-2 Two typical executions of the FileStatistics program