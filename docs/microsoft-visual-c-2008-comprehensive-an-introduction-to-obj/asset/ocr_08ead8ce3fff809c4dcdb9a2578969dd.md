+   4. Declare a variable to use as an array subscript, then write each name to the output file.
+   
+   int x;
+   for(x = 0; x < names.Length; ++x)
+       writer.Writeline(names[x]);

+   5. Close the StreamWriter and the FileStream. Also add two closing curly braces—one for the Main() method and one for the class.
+   
+   writer.Close();
+   file.Close();
+   }

+   6. Save the file as CreateNameFile.cs. Compile and execute it. Using My Computer or Windows Explorer, open the newly created Names.txt file in a text editor. The file contents appear in Figure 13-22.

![](bbox=[0.66, 0.315, 0.96, 0.495])

Figure 13-22 File created by CreateNameFile program

# READING FROM A FILE

In the next steps, you will read the text from the file created by the CreateNameFile program.

# To read text from a file:

+   1. Start a new file in your text editor as follows:
+   
+   using System;
+   using System.IO;
+   public class ReadNameFile
+   {

+   2. Start a Main() method that declares a FileStream that uses the same filename as the one created by the CreateNameFile program. Declare the file mode to be Open and the access to be Read. Declare a StreamReader with which to associate the file. Also declare an integer that counts the names read and a string that holds the names.
+   
+   public static void Main()
+   {
+       FileStream file = new FileStream("Names.txt",
+       FileMode.Open, FileAccess.Read);
+       StreamReader reader = new StreamReader(file);
+       int count = 1;
+       string name;