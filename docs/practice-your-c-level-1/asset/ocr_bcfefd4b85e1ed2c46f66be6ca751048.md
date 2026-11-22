```
fullFileName = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
Path.DirectorySeparatorChar + fileName;
FileInfo fio1 = new FileInfo(fullFileName);
double fileSize = fio1.Length;
Console.WriteLine("The size of {0} = {1} bytes", fullFileName, fileSize);
Console.ReadKey();
}
}
```

+   8. Write a program which copies the text file `sample01.txt` to a new file on the `Desktop` named `sample02.txt`, ensuring that the target file does not already exist before attempting to copy it. If it already exists, then exit the program.
+   Hint: `File.Exists`, `File.Copy`
+   ```csharp
+   using System;
+   using System.IO;
+   namespace PracticeYourCSharp
+   {
+       class Program
+       {
+           static void Main(string[] args)
+           {
+               string fileName01 = "sample01.txt";
+               string fileName02 = "sample02.txt";
+               string sTarget, sNewTarget;
+               sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
+               Path.DirectorySeparatorChar + fileName01;
+               sNewTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
+               Path.DirectorySeparatorChar + fileName02;
+               if (File.Exists(sNewTarget))
+               {
+                   Console.WriteLine("{0} already exists...quitting", fileName02);
+                   Console.ReadKey();
+                   return;
+               }
+               File.Copy(sTarget, sNewTarget);
+               Console.WriteLine("file copied");
+               Console.ReadKey();
+           }
+       }
+   }
+   ```

+   9. Append the following text to the contents of the already existing file `sample01.txt`: “Mary did have a little lamb!”.
+   Put it on a new line in the file.
+   ```csharp
+   using System;
+   using System.IO;
+   namespace PracticeYourCSharp
+   {
+       class Program
+       {
+           static void Main(string[] args)
+           {
+               string fileName = "sample01.txt";
+               string sAddition = "\r\nMary did have a little lamb!";
+               string sTarget;
+               sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
+               Path.DirectorySeparatorChar + fileName;
+               if (File.Exists(sTarget) == false)
+               {
+   ```