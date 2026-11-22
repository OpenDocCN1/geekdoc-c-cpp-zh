```
static void Main(string[] args)
{
    string[] sDirNames;
    Environment.CurrentDirectory =
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
    sDirNames = Directory.GetFiles(Environment.CurrentDirectory, "*.doc");
    if (sDirNames.Length == 0)
    Console.WriteLine("There are no files on the desktop");
    else
    {
    Console.WriteLine("Here is the list of files:");
    foreach (string s in sDirNames)
    {
    Console.WriteLine("\t{0}", s);
    }
    }
    Console.ReadKey());
}
}
```

12. Print the names of all of the files that are on the Desktop and in subfolders thereof (all subfolders, recursively that is) that have an extension of .doc.

```
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] sDirNames;
            Environment.CurrentDirectory =
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
            sDirNames = Directory.GetFiles(Environment.CurrentDirectory, "*.doc",
            SearchOption.AllDirectories);
            if (sDirNames.Length == 0)
            Console.WriteLine("There are no files on the desktop");
            else
            {
            Console.WriteLine("Here is the list of files:");
            foreach (string s in sDirNames)
            {
            Console.WriteLine("\t{0}", s);
            }
            }
            Console.ReadKey();
        }
    }
}
```

13. Print out, in local time as well as in UTC, the creation time of the earlier created directory Dir_A. Hint: Directory.GetCreationTime()

```
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
```