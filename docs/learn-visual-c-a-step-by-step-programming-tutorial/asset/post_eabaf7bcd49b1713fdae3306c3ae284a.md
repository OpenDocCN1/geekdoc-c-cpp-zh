
an acceptable input file to another application. Visual C# to the rescue:

![](img/da3db8c23c9184c7b36b2733f0aad18a_622_0.png)

In this diagram, Application 1 writes an exported data file that is read by the Visual C# application. This application writes a data file in an input format required by Application 2.

You will find that you can use Visual C# to read a sequential file in any format and, likewise, write a file in any format. As we said, the ability to read and generate sequential files is a very powerful capability of Visual C#.

## Sequential File Output (Variables)

We will first look at writing values of variables to sequential files. The initial step in accessing any sequential file (either for input or output) is to open the file, knowing the name of the file. Visual C# uses the StreamWriter class to open a file for output. This class uses the Visual C# IO (input/output) namespace, so for any application using file input and output, you will need to add this line to the code: using System.IO;

You will see similar using statements at the very top of the code window. These statements load in needed system utilities. Type it there. If you omit the line and try to use any file input/output functions you will receive an error message something like: The type or namespace name 'StreamWriter' could not be found (are you missing a using directive or an assembly reference?) The constructor for opening a sequential file (myFile) for output is: StreamWriter outputFile = new StreamWriter(myFile);

where myFile is the name (a string) of the file to open and outputFile is the returned StreamWriter object used to write variables to disk. The filename must be a complete path to the file. As you type this line, the Intellisense feature of the IDE will help you fill in the arguments.

A word of warning - when you open a file using the StreamWriter class, if the file already exists, it will be erased immediately! So, make sure you really want to overwrite the file. Using the SaveFileDialog control (discussed in this chapter) can prevent accidental overwriting. Just be careful. You can open and add to an existing sequential file by opening it using this overloaded version of the constructor: StreamWriter outputFile = new StreamWriter(myFile, true);

The second argument (true) is a bool type specifying you want to add information. If the file doesn't exist or can't be found, it will be created as an empty file.

When done writing to a sequential file, it must be closed using the Close method. For our example, the syntax is: outputFile.Close();

Once a file is closed, it is saved on the disk under the path (if used) and filename used to open the file.

Information (variables or text) is written to a sequential file in an appended fashion. Separate Visual C# statements are required for each appending. There are two different ways to write variables to a sequential file. You choose which method you want based on your particular application.

The first method uses the Write method. For a file opened as outputFile, the syntax is to print a variable named myVariable is: outputFile.Write(myVariable);

This statement will append the specified variable to the current line in the sequential file. If you only use Write for output, everything will be written in one very long line. And, if no other characters (delimiters) are entered to separate variables, they will all be concatenated together.

Example using Write method:
```
int a;
string b;
double c, e;
bool d;
StreamWriter outputFile = new StreamWriter("c:\junk\testout.txt"); outputFile.Write(a);
outputFile.Write(b);
outputFile.Write(c);
outputFile.Write(d);
outputFile.Write(e);
outputFile.Close();
```

After this code runs, the file c:\junk\testOut.txt will have a single line with all five variables (a, b, c, d, e) concatenated together. This, of course, assumes proper values have been assigned to each of the variables.

The other way to write variables to a sequential file is WriteLine, the companion to Write. Its syntax is: outputFile.WriteLine(myVariable);

This method works identically to the Write method with the exception that a ‘carriage return’ is added, moving down a line in the file once the write is complete. It can be used to insert blank lines by omitting the variable.

Example using WriteLine method:
```
int a;
string b;
double c, e;
bool d;
StreamWriter outputFile = new StreamWriter("c:\junk\testout.txt"); outputFile.WriteLine(a);
outputFile.WriteLine(b);
outputFile.WriteLine(c);
outputFile.WriteLine(d);
outputFile.WriteLine(e);
outputFile.Close();
```

After this code runs, the file c:\junk\testout.txt will have five lines, each of the variables (a, b, c, d, e) on a separate line.

## Application Path

We have seen the StreamWriter object needs a path to the file to be opened. Many times, the file we want to open (for either writing or reading) is located in the same directory as the application executable file (the Bin\Debug folder for our projects, but could be different when users install an application). How do we know what directory that is? Visual C# maintains a parameter that has the location of an application's executable file. That path is a string data type defined by: Application.StartupPath

When a user installs an application on their own machine (using a Setup program like that developed in Class 5), this same parameter will hold the executable location.

As an example, to use this parameter to open a file (for writing) named testOut.txt and store it in the current application directory, we would use the statement: StreamWriter outputFile = new StreamWriter(Application.StartupPath + "\\testOut.txt"); Note an additional backslash (\\) must be appended to the path, before adding the file name. We will use the Application.StartupPath parameter whenever we need to open or save files within the application directory (data files or initialization files are examples).

## Writing Variables to Sequential Files

- 1. Start a new project. We will build a simple application that writes data to sequential files using each of the two methods for doing such writing. The Application.StartupPath parameter will be used to save the file. Add a label control to the form in your new project.

- 2. Set the properties of the form and each control:

| Name | frmWrite |
|---|---|
| FormBorderStyle | FixedSingle |
| StartPosition | CenterScreen |
| Text | Sequential File Output |

| Name | lblPath |
|---|---|
| AutoSize | False |
| BackColor | White |
| Text | [Blank] |

The form should look something like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_632_0.png)

- 3. Add this line at the top of the code window with the other using statements: using System.IO;

- 4. Use this code in the frmWrite_Load event: private void frmWrite_Load(object sender, EventArgs e)

```
{
 // variables
 int v1 = 5;
 String v2 = "Visual C# 2015 is fun";
 double v3 = 1.23;
 int v4 = -4;
 bool v5 = true;
 String v6 = "Another string type ";

 lblPath.Text = Application.StartupPath;

 // open and write file for Write method
 StreamWriter outputFile1 = new StreamWriter(Application.StartupPath + "\\test1.txt");
 outputFile1.Write(v1);
 outputFile1.Write(v2);
 outputFile1.Write(v3);
 outputFile1.Write(v4);
 outputFile1.Write(v5);
 outputFile1.Write(v6);
 outputFile1.Close();

 // open and write file for WriteLine method
 StreamWriter outputFile2 = new StreamWriter(Application.StartupPath + "\\test2.txt");
 outputFile2.WriteLine(v1); outputFile2.WriteLine(v2);
 outputFile2.WriteLine(v3);
 outputFile2.WriteLine(v4);
 outputFile2.WriteLine(v5);
 outputFile2.WriteLine(v6);
 outputFile2.Close();
}
```

This code writes six variables of different types to two different sequential files (using the two different printing methods).

- 5. Save the application (saved in Example 7-1 folder in LearnVCS\VCS Code\Class 7 folder) and run it. Two files will be written to the folder containing the Example 7-1 executable file (the application path). That folder will be displayed in the label control:

![](img/da3db8c23c9184c7b36b2733f0aad18a_633_0.png)

In that folder will be two files: test1.txt (written using Write function) and test2.txt (written using WriteLine function) Open each file using Windows Notepad and notice how each file is different. Pay particular attention to how variables of different types are represented. My files look like this: test1.txt (uses Write)
