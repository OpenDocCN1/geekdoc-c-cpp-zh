```
public bool WriteFile(string path)
{
    bool canAccess = false;
    try
    {
        using (StreamWriter writer
            = File.CreateText(path))
        {
            writer.WriteLine(
                "Lorem ipsum dolor sit amet...");
            canAccess = true;
        }
    }
    catch (SecurityException)
    {
        canAccess = false;
    }
    return canAccess;
}
```

+   4. Build the PermissionDemolibrary project and verify that there are no error messages.

+   5. Add a new project based on the Console Application template. Name the project as PermissionsDemoApplication.

+   6. Click Project > Add Reference.

+   7. Select the Projects tab, click PermissionDemoLibrary, and then click OK.

+   8. Modify the code in the Program class with the following code:

```
using System;
using System.IO;
using System.Reflection;
using System.Security;
using System.Security.Permissions;
using PermissionDemoLibrary;

namespace PermissionDemoApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "TestFile.txt";
            string path = Path.GetDirectoryName(
                Assembly.GetExecutingAssembly()
                .Location) + fileName;

            var permSet = new
            PermissionSet(PermissionState.None);
            permSet.AddPermission(
                new SecurityPermission(
                SecurityPermissionFlag.Execution));
            //permSet.AddPermission(
            // new FileIOPermission(
            // FileIOPermissionAccess.AllAccess,
            // path));
        }
    }
}
```