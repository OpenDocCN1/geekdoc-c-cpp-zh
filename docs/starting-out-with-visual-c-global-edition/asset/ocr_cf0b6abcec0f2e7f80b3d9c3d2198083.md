with the file object. We say that the variable references the object. This variable is used to carry out any operations that are performed on the file. This concept is shown in Figure 5-19.

# Figure 5-19 A variable referencing a file object that is associated with a file

![](bbox=[0.3, 0.16, 0.7, 0.3])

You will be using two classes from the .NET Framework to create file objects. When you want to write data to a text file, you use the StreamWriter class, and when you want to read data from a text file you use the StreamReader class. These classes are in the System.IO namespace in the .NET Framework, so you will need to write the following directive at the top of your programs:

```
using System.IO;
```

NOTE: In programming terminology, files are considered streams of data. In C#, you use a StreamWriter object to open a stream, such as a file, and write data to it. You use a StreamReader object to open a stream, such as a file, and read data from it.

# Writing Data to a File with a StreamWriter Object

You can use the StreamWriter class's WriteLine method to write a line of text to a file. Let's suppose you want to write a program that creates a text file named courses.txt and writes the names of the courses you are taking to the file. The following code sample shows how you can do this:

```
1 StreamWriter outputFile;
2 outputFile = File.CreateText("courses.txt");
3
4 outputFile.WriteLine("Intro to Computer Science");
5 outputFile.WriteLine("English Composition");
6 outputFile.WriteLine("Calculus I");
7 outputFile.WriteLine("Music Appreciation");
8
9 outputFile.Close();
```

Let's look at each line of code.

Line 1: This statement declares a variable named outputFile, which can be used to reference a StreamWriter object.

Line 2: In a nutshell, this statement opens the file to which you will be writing data. It does so by calling the File.CreateText method, passing the string "courses.txt" as an argument. The File.CreateText method does the following:

+   - It creates a text file with the name specified by the argument. If the file already exists, its contents are erased.
+   - It creates a StreamWriter object in memory, associated with the file.
+   - It returns a reference to the StreamWriter object.