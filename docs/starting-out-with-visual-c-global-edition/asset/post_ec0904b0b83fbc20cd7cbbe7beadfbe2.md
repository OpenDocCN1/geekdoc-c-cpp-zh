
the file Friend.txt. (You might not see the .txt extension, depending on how your system is set up.) Click the Open button.

Step 5: You should now see the contents of the Friend.txt file in Visual Studio. Figure 5-28 shows an example. Notice that the names that you entered were appended to the file each time you clicked the Write Name button. When you are finished examining the contents of the file, you can close its tab. We come back to this project in the next tutorial.

Figure 5-28 Sample contents of the Friend.txt file shown in Visual Studio

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_325_0.png)

Program 5-5 Partial code for Form1 in the Friend File application

```
private void writeNameButton_Click(object sender, EventArgs e)
{
   try
   {
      // Declare a StreamWriter variable.
      StreamWriter outputFile;

      // Open the Friend.txt file for appending,
      // and get a StreamWriter object.
      outputFile = File.AppendText("Friend.txt");

      // Write the friend's name to the file.
      outputFile.WriteLine(nameTextBox.Text);

      // Close the file.
      outputFile.Close();

      // Let the user know the name was written.
      MessageBox.Show("The name was written.");

      // Clear the nameTextBox control.
      nameTextBox.Text = "";

      // Give the focus to the nameTextBox control.
      nameTextBox.Focus();
   }
   catch (Exception ex)
   {
      // Display an error message.
      MessageBox.Show(ex.Message);
   }
}
```

## Specifying the Location of an Output File

When you call the File.CreateText or File.AppendText methods to open a file, you pass the filename as a string argument. If the filename that you pass as an argument does not contain the file's path, the file's location will be the bin\Debug folder, under the application's project folder. You saw this in Tutorials 5-4 and 5-5 when you opened the Friend.txt file in Visual Studio.

If you want to open a file in a different location, you can specify a path as well as a filename in the argument that you pass to the File.CreateText or File.AppendText method. If you specify a path in a string literal, be sure to prefix the string with the @ character. Here is an example:

```
StreamWriter outputFile;
outputFile = File.CreateText(@"C:\Users\Chris\Documents\Names.txt");
```

TIP: You can also let the user specify the file location. See Section 5.7 for more information on the SaveFileDialog control.

## Reading Data from a File with a StreamReader Object

To read data from a text file, you create a StreamReader object. You can then use the StreamReader class's ReadLine method to read a line of text from a file. For example, suppose a file named Students.txt exists and contains the four names shown in Figure 5-29.

Figure 5-29 Contents of the Students.txt file

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_326_0.png)

Let's suppose you want to write a program that reads the four names from the Students.txt file and displays them in message boxes. The following code sample shows how you can do this. (This code sample is taken from the Student Names project, in the Chap05 folder of this book's Student Sample Programs.)

```
1 try
2 {
3 // Declare a variable to hold an item read from the file.
4 string studentName;
5
6 // Declare a StreamReader variable.
7 StreamReader inputFile;
8
9 // Open the file and get a StreamReader object.
10 inputFile = File.OpenText("Students.txt");
11
12 // Read and display the first name.
13 studentName = inputFile.ReadLine();
14 MessageBox.Show(studentName);
15
16 // Read and display the second name.
17 studentName = inputFile.ReadLine();
18 MessageBox.Show(studentName);
19
20 // Read and display the third name.
21 studentName = inputFile.ReadLine();
22 MessageBox.Show(studentName);
23
24 // Read and display the fourth name.
25 studentName = inputFile.ReadLine();
26 MessageBox.Show(studentName);
27
28 // Close the file.
29 inputFile.Close();
30 }
31 catch (Exception ex)
32 {
33 // Display an error message.
34 MessageBox.Show(ex.Message);
35 }
```

Let's take a closer look at the code.

Line 1: This is the beginning of a try-catch statement. An exception will be thrown in the try block if a problem occurs while the file is being opened or while an item is being read from the file. If that happens, the program jumps to the catch clause in line 31.

Line 4: This statement declares a string variable named studentName. Each time we read a line of text from the file, we assign it to this variable.

Line 7: This statement declares a variable named inputFile that can be used to reference a StreamReader object.

Line 10: This statement opens the file from which we will be reading data. It does so by calling the File.OpenText method, passing the string "Students.txt" as an argument. The File.OpenText method does the following:

- It opens an existing text file with the name specified by the argument. If the file does not exist, an exception is thrown.
- It creates a StreamReader object in memory associated with the file.
- It returns a reference to the StreamReader object.

Notice that an assignment operator assigns the value returned from the File.OpenText method to the inputFile variable. This causes the inputFile variable to reference the StreamReader object that was created by the method.

Line 13: This statement calls the inputFile.ReadLine method, which reads a line of text from the file. The line of text is returned as a string from the method and assigned to the studentName variable. Since this statement reads the first line of text from the file, the studentName variable is assigned the string "Joe Morrell".

Line 14: This statement displays the contents of the studentName variable in a message box.

Lines 17 and 18: The statement in line 17 reads the next line of text from the file and assigns it to the studentName variable. After this line executes, the studentName variable is assigned the string "Chris Rich". The statement in line 18 displays the contents of the studentName variable in a message box.

Lines 21 and 22: The statement in line 21 reads the next line of text from the file and assigns it to the studentName variable. After this line executes, the studentName variable is assigned the string "Kathryn Stevens". The statement in line 22 displays the contents of the studentName variable in a message box.

Lines 25 and 26: The statement in line 25 reads the next line of text from the file and assigns it to the studentName variable. After this line executes, the studentName variable is assigned the string "Carly Colombo". The statement in line 26 displays the contents of the studentName variable in a message box.

Line 29: This statement closes the Students.txt file.

## The Read Position

When a program works with an input file, a special value known as a read position is internally maintained for that file. A file's read position marks the location of the next item that will be read from the file. When an input file is opened, its read position is initially set to the first item in the file. As items are read from the file, the read position moves forward, toward the end of the file. Let's see how this works in the previous code sample (from the Student Names project). After the statement in line 10 executes, the read position for the Students.txt file is positioned as shown in Figure 5-30.

Figure 5-30 The initial read position

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_328_0.png)

The ReadLine method call in line 13 reads an item from the file's current read position and assigns that item to the studentName variable. Once this statement executes, the studentName variable is assigned the string "Joe Morrell". In addition, the file's read position is advanced to the next item in the file, as shown in Figure 5-31.

Figure 5-31 Read position after the first ReadLine method call

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_328_1.png)

The ReadLine method call in line 17 reads an item from the file's current read position and assigns that value to the studentName variable. Once this statement executes, the studentName variable is assigned the string "Chris Rich". The file's read position is advanced to the next item, as shown in Figure 5-32.

Figure 5-32 Read position after the second ReadLine method call

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_328_2.png)
