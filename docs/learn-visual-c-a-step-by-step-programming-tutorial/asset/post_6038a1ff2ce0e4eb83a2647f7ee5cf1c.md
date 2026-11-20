
## Run-Time Error Trapping and Handling

Run-time errors (referred to in Visual C# as exceptions) are "catchable." That is, Visual C# recognizes an error has occurred and enables you to catch it and take corrective action (handle the error). As mentioned, if an error occurs and is not caught, your program will usually end in a rather unceremonious manner. Most run-time errors occur when your application is working with files, either trying to open, read, write or save a file. Other common run-time errors are divide by zero, overflow (exceeding a data type's range) and improper data types.

Visual C# uses a structured approach to catching and handling exceptions. The structure is referred to as a try/catch/finally block. And the annotated syntax for using this block is: try

```
{
    // here is code you try where some kind of
    // error may occur
}
catch (ExceptionType ex)
{
    // if error described by exception of ExceptionType
    // occurs, process this code
}
catch (Exception ex)
{
    // if any other error occurs, process this code
}
finally
{
    // Execute this code whether error occurred or not
    // this block is optional
}
// Execution continues here
```

The above code works from the top, down. It 'tries' the code between try and the first catch statement. If no error is encountered, any code in the finally block will be executed and the program will continue after the right brace closing the try/catch/finally block. If an exception (error) occurs, the program will look to find, if any, the first catch statement (you can have multiple catch statements and must have at least one) that matches the exception that occurred. If one is found, the code in that respective block is executed (code to help clear up the error – the exception handling), then the code in the finally block, then program execution continues after the closing brace. If an error occurs that doesn't match a particular exception, the code in the 'generic' catch block is executed, followed by the code in the finally block. And, program execution continues after the closing brace.

This structure can be used to trap and handle any Type of exception defined in the Visual C# Exception class. There are hundreds of possible exceptions related to data access, input and output functions, graphics functions, data types and numerical computations. Here is a list of example exception types (their names are descriptive of the corresponding condition):

- ArgumentException
- ArgumentOutOfRangeException
- ArrayTypeMismatchException
- DllNotFoundException
- FormatException
- DirectoryNotFoundException
- FileNotFoundException
- OutOfMemoryException
- ArgumentNullException
- ArithmeticException
- DivideByZeroException
- Exception
- IndexOutOfRangeException
- EndOfStreamException
- IOException
- OverflowException

Let's take a closer look at the catch block. When you define a catch block, you define the exception type you want to catch. For example, if want to catch a divide by zero condition, a DivideByZeroException, we use: catch (DivideByZeroException ex)

```
{
// Code to execute if divide by zero occurs
}
```

If in the try block, a divide by zero occurs, the code following this catch statement will be executed. You would probably put a message box here to tell the user what happened and provide him or her with options of how to fix the problem. To help with the messaging capability, the optional variable you define as the exception (ex, in this case) has a Message property you can use. The message is retrieved using ex.Message.

A try block may be exited using the break statement. Be aware any code in the finally block will still be executed even if break is encountered. Once the finally code is executed, program execution continues after the brace closing the try block.

### Example of try block to catch a "file not found" error: try

```
{
// Code to open file
}
catch (FileNotFoundException ex)
{
// message box describing the error
MessageBox.Show(ex.Message, "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
}
finally
{
 //Code to close file (even if error occurred)
}
```

### Example of try block to catch a "formatting" error (happens when trying to convert an empty text string to a numeric value): try

```
{
 // Code to format text string
}
catch (FormatException ex)
{
 // write code that just sets numeric value to 0.0
}
finally
{
 //Code to close file (even if error occurred)
}
```

### Example of a generic error catching routine: try

```
{
 // Code to try
}
catch (Exception ex)
{
 // message box describing the error
 MessageBox.Show(ex.Message, "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
}
finally
{
 //Code to finish the block
}
```

We've only taken a brief look at the structured run-time error handling capabilities of Visual C#. It is difficult to be more specific without knowing just what an application's purpose is. You need to know what type of errors you are looking for and what corrective actions should be taken if these errors are encountered. As you build and run your own applications, you will encounter run-time errors. These errors may be due to errors in your code. If so, fix them. But, they may also be errors that arise due to some invalid inputs from your user, because a file does not meet certain specifications or because a disk drive is not ready. You need to use error handling to keep such errors from shutting down your application, leaving your user in a frustrated state.

### Example 7-8

### Note Editor – Error Trapping

- Many times, users may delete files (including configuration files) not knowing what they're doing. In this example, we modify the Note Editor application (again) so that if the configuration file cannot be found, the program will still run. We use error trapping to catch the 'file not found' exception. If the file can't be found, we'll establish values for the four missing format variables and continue Load Example 7-7 (saved in the Example 7-7 folder in LearnVCSE/VSCE Code/Class 7 folder). Make sure the note.ini file is not in your project's Bin/Debug folder. We want to see if our program works without it.

- Modify the frmEdit Load event to enable error trapping (new code is shaded): private void frmEdit_Load(object sender, EventArgs e)

```
{
    int i;
    try
    {
        // Open configuration file and set font values
        StreamReader inputFile = new StreamReader("note.ini");
        mnuFmtBold.Checked =
        Convert.ToBoolean(inputFile.ReadLine());
        mnuFmtItalic.Checked =
        Convert.ToBoolean(inputFile.ReadLine());
        mnuFmtUnderline.Checked =
        Convert.ToBoolean(inputFile.ReadLine());
        i = Convert.ToInt32(inputFile.ReadLine());
        switch (i)
        {
            case 1:
            mnuFmtSizeSmall.PerformClick();
            break;
            case 2:
            mnuFmtSizeMedium.PerformClick();
            break;
            case 3:
            mnuFmtSizeLarge.PerformClick();
            break;
        }
        inputFile.Close();
    }
}
catch (FileNotFoundException)
{
    MessageBox.Show("Configuration file not found.", "Default Reset");
    mnuFmtBold.Checked = false;
    mnuFmtItalic.Checked = false;
    mnuFmtUnderline.Checked = false;
    mnuFmtSizeSmall.PerformClick();
}

ChangeFont();
}
```

In this code, if the file is not found, the **catch** block establishes values for the bold, italic and underline status (all False) and a font size (small). This allows the program to run to completion.

- Save your application (saved in **Example 7-8** folder in the **LearnVCSE/VCSE Code/Class 7** folder).

![](img/da3db8c23c9184c7b36b2733f0aad18a_703_0.png)

Run it and you should see this:

If you don't get this message and the program runs, stop the application and delete the **note.ini** file from the project's **Bin/Debug** folder. Then, run again and you should see the above message box generated in the catch block.

Choose some formatting features, stop the application and run it again. The error message box will not be seen – why? The reason you don't see the error message again is that when you exited the program, it wrote the **note.ini** file in the proper folder. The neat thing about such code is that we fixed a problem without the user even knowing there was a problem.
