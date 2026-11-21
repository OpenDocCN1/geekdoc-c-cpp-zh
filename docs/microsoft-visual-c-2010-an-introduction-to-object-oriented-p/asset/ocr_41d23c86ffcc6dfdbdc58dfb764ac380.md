# Reading from a File

In the next steps, you will read the text from the file created by the CreateNameFile program.

# To read text from a file:

+   1. Start a new file in your text editor as follows:
+      using System;
+      using System.IO;
+      public class ReadNameFile
+      {
+   
+   2. Start a Main() method that declares a FileStream that uses the same filename as the one created by the CreateNameFile program. Declare the file mode to be Open and the access to be Read. Declare a StreamReader with which to associate the file. Also declare an integer that counts the names read and a string that holds the names.
+      public static void Main()
+      {
+         FileStream file = new FileStream("Names.txt",
+         FileMode.Open, FileAccess.Read);
+         StreamReader reader = new StreamReader(file);
+         int count = 1;
+         string name;
+   
+   3. Display a heading and read the first line from the file. While a name is not null, display a count and a name, and increment the count.
+      Console.WriteLine("Displaying all names");
+      name = reader.ReadLine();
+      while(name != null)
+      {
+         Console.WriteLine("" + count + " " + name);
+         name = reader.ReadLine();
+         ++count;
+      }
+   
+   4. Close the StreamReader and the File, and add closing curly braces for the method and the class.
+         reader.Close();
+         file.Close();
+         }
+   
+   5. Save the file as ReadNameFile.cs. Compile and execute it. The output appears in Figure 14-23.