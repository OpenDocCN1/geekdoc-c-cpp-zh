
## QueryContentsLINQ.Program

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
namespace QueryContentsLINQ
{
    class Program
    {
        static void Main(string[] args)
        {
            // Modify this path as necessary.
            // string startFolder = @"C:\program files\Microsoft Visual Studio 9.0\";
            // Take a snapshot of the file system.
            IEnumerable<System.IO.FileInfo> fileList = GetFiles(startFolder);

            string searchTerm = @"Visual Studio";
            // searchTerm contains the query, not the results.
            // Because it is an IEnumerable<string>.
            var fileQueryMatchingFiles = from file in fileList
                                         where file.Extension == ".htm"
                                         where file.Name.ToLower().Contains(searchTerm.ToLower())
                                         select file.FullName;

            // Execute the query.
            Console.WriteLine("The term \"{0}\" was found in:", searchTerm);
            foreach (string filename in fileQueryMatchingFiles)
            {
                Console.WriteLine(filename);
            }

            // Keep the console window open in debug mode.
            Console.WriteLine("Press any key to exit...");
            Console.ReadKey();
        }

        // Read the contents of the file.
        static string GetFileText(string fileName)
        {
            string fileContents = String.Empty;
            // If the file has been deleted since we took the snapshot, ignore it and return the empty string.
            if (System.IO.File.Exists(fileName))
            {
                fileContents = System.IO.File.ReadAllText(fileName);
            }
            return fileContents;
        }

        // This method assumes that the application has discovery permissions for all folders under the specified path.
        static IEnumerable<System.IO.FileInfo> GetFiles(string path)
        {
            if (!(System.IO.Directory.Exists(path))
            {
                throw new System.IO.DirectoryNotFoundException(path);
            }

            List<System.IO.FileInfo> files = new List<System.IO.FileInfo>();
            List<System.IO.FileInfo> folders = new List<System.IO.FileInfo>();

            foreach (string name in fileNames)
            {
                files.Add(new System.IO.FileInfo(name));
            }
            return files;
        }
    }
}
```

Figure 4.28 Coding for the example project QueryContentsLINQ.

- P. The foreach loop is executed to add all searched file names into the nongeneric collection List<T> object files.
- Q. All of those files are returned to the calling method.

Now you can build and run the project by clicking the Debug/Start Debugging menu item. All files that have the extension .htm, and under the path C:\program files\Microsoft Visual Studio 9.0, and whose name contains the keyword “Visual Studio” are found and displayed as this project runs.

Press any key on the keyboard to exit this project.

A complete C# Console project named QueryContentsLINQ can be found in the folder DBProjects/Chapter 4 located at the accompanying ftp site. Next let’s have a discussion about another query related to LINQ to Objects, the LINQ and Reflection.

## 4.4.4 LINQ and Reflection

The .NET Framework 3.5 class library reflection APIs can be used to examine the metadata in a .NET assembly and create collections of types, type members, parameters, and so on that are in that assembly. Because these collections support the generic IEnumerable interface, they can be queried by using LINQ to Objects query.

To make it simple and easy, in this section we use one example project to illustrate how LINQ can be used with reflection to retrieve specific metadata about methods that match a specified search criterion. In this case, the query will find the names of all the methods in the assembly that return enumerable types such as arrays.

Create a new C# console project and name it QueryReflectionLINQ. Open the code window of this new project and enter the codes shown in Figure 4.29 into this window. Let’s take a closer look at this piece of code to see how it works.

- A. The namespace System.Reflection is added into the namespace declaration part of this project since we need to use some components defined in this namespace in this coding.
- B. An Assembly object is created with the Load() method and is executed to load and assign this new Assembly to the instance assembly.
- C. The LINQ query is created and initialized with three clauses. The GetTypes() method is used to obtain the data type of all queried methods. The first where clause is used to filter methods in the Public type. The second from clause is used to get the desired methods based on the data type Public. The second where clause is used to filter all methods with three criteria: (1) the returning type of the method is array; (2) those methods should have a valid interface; and (3) the returning type of those methods should not be System.String. Also the queried methods’ names are converted to string.
- D. Two foreach loops are utilized here. The first one is used to retrieve and display the data type of the queried methods, and the second one is used to retrieve and display the names of the queried methods.
- E. The purpose of these two coding lines is to allow users to run this project in a Debugging mode.

Now you can build and run the project by clicking the Debug/Start Debugging menu item. The running results are displayed in the console window. A complete C# Console project named QueryReflectionLINQ can be found in the folder DBProjects/Chapter 4 located at the accompanying ftp site (see Chapter 1).

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Reflection;

namespace QueryReflectionLINQ
{
    class Program
    {
        static void Main(string[] args)
        {
            Assembly assembly = Assembly.Load("System.Core, Version=3.5.0.0, Culture=neutral, " +
                "PublicKeyToken=b77a5c561934e089");
            var pubTypesQuery = from type in assembly.GetTypes()
                where type.IsPublic
                from method in type.GetMethods()
                where method.ReturnType.IsArray
                && (method.ReturnType.GetArrayElementType() == typeof(System.Collections.Generic.IEnumerable<>)
                && method.ReturnType.FullName == "System.String")
                group method.ToString() by type.ToString();
            foreach (var groupMethods in pubTypesQuery)
            {
                Console.WriteLine("{0}:", groupMethods.Key);
                foreach (var method in groupMethods)
                {
                    Console.WriteLine(" {0}", method);
                }
            }
            Console.WriteLine("Press any key to exit ...");
            Console.ReadKey();
        }
    }
}
```

Figure 4.29 Coding for the example project QueryReflectionLINQ.

## 4.5 LINQ TO DATASET

As we discussed in the previous section, LINQ to DataSet is a subcomponent of LINQ to ADO.NET. The DataSet, of which we provided a very detailed discussion in Chapter 3, is one of the most widely used components in ADO.NET, and it is a key element of the disconnected programming model upon which ADO.NET is built. Despite this prominence, however, the DataSet has limited query capabilities.

LINQ to DataSet enables you to build richer query capabilities into DataSet by using the same query functionality that is available for many other data sources. Because the LINQ to DataSet is built on the existing ADO.NET 2.0 architecture, the codes developed by using ADO.NET 2.0 will continue to function in a LINQ to DataSet application without modifications. This is a very valuable advantage since any new component has its own architecture and tools with a definite learning curve needed in order to understand it.

Among all LINQ to DataSet query operations, the following three are most often implemented in most popular applications:

- 1. Perform operations to DataSet objects.
- 2. Perform operations to DataRow objects using the extension methods.
- 3. Perform operations to DataTable objects.
