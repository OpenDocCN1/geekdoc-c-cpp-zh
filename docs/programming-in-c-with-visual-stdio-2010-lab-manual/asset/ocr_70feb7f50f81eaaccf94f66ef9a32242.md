9. At the end of the method, return the value in the fname variable.
Your code should resemble the following code example.

```
...
    fname = openFileDlg.FileName;
    return fname;
}
...
```

# Task 3: Implement a new class to read and write text to a file

+   1. Add a new class named TextFileOperations to the FileEditor project.
+   You will use this class to wrap some common file operations. This scheme enables you to change the way in which files are read from or written to without affecting the rest of the application:

+   a. In Solution Explorer, right-click the FileEditor project, point to Add, and then click Class.

+   b. In the Add New Item - FileEditor dialog box, in the Name box, type TextFileOperations.cs and then click Add.

+   2. At the top of the class file, add a statement to bring the System.IO namespace into scope.
+   Your code should resemble the following code example.

```
...
using System.Text;
using System.IO;

namespace FileEditor
{
    ...
}
```

+   3. In the TextFileOperations class, add a public static method named ReadTextFileContents. The method should accept a string parameter named fileName, and return a string object.
+   Your code should resemble the following code example.