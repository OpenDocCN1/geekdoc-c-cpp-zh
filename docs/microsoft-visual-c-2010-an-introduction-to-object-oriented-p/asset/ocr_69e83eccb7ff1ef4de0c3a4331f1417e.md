| Method | Description |
| :--- | :--- |
| CreateDirectory() | Creates a directory |
| Delete() | Deletes a directory |
| Exists() | Returns true if the specified directory exists |
| GetCreationTime() | Returns a DateTime object specifying when a directory was created |
| GetDirectories() | Returns a string array that contains the names of the subdirectories in the specified directory |
| GetFiles() | Returns a string array that contains the names of the files in the specified directory |
| GetLastAccessTime() | Returns a DateTime object specifying when a directory was last accessed |
| GetLastWriteTime() | Returns a DateTime object specifying when a directory was last modified |
| Move() | Moves a directory to the specified location |

Table 14-2 Selected Directory class methods

Figure 14-3 contains a program that prompts a user for a directory and then displays a list of the files stored within it. Figure 14-4 shows two typical executions of the program.

```
using System;
using System.IO;
public class DirectoryInformation
{
    public static void Main()
    {
        string directoryName;
        string[] listOfFiles;
        Console.Write("Enter a folder >> ");
        directoryName = Console.ReadLine();
        if(Directory.Exists(directoryName))
        {
            Console.WriteLine("Directory exists, " +
            "and it contains the following: ");
            listOfFiles = Directory.GetFiles(directoryName);
            for(int x = 0; x < listOfFiles.Length; ++x);
            Console.WriteLine(" {0}", listOfFiles[x]);
        }
        else
        {
            Console.WriteLine("Directory does not exist");
        }
    }
}
```

Figure 14-3 The DirectoryInformation program