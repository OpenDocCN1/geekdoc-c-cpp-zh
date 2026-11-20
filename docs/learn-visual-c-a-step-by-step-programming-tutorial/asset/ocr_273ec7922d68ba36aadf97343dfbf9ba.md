This structure can be used to trap and handle any Type of exception defined in the Visual C# Exception class. There are hundreds of possible exceptions related to data access, input and output functions, graphics functions, data types and numerical computations. Here is a list of example exception types (their names are descriptive of the corresponding condition):

+   - ArgumentException
+   - ArgumentOutOfRangeException
+   - ArrayTypeMismatchException
+   - DllNotFoundException
+   - FormatException
+   - DirectoryNotFoundException
+   - FileNotFoundException
+   - OutOfMemoryException
+   - ArgumentNullException
+   - ArithmeticException
+   - DivideByZeroException
+   - Exception
+   - IndexOutOfRangeException
+   - EndOfStreamException
+   - IOException
+   - OverflowException

Let's take a closer look at the catch block. When you define a catch block, you define the exception type you want to catch. For example, if want to catch a divide by zero condition, an DivideByZeroException, we use: catch (DivideByZeroException ex)

```
{
// Code to execute if divide by zero occurs
}
```

If in the try block, a divide by zero occurs, the code following this catch statement will be executed. You would probably put a message box here to tell the user what happened and provide him or her with options of how to fix the problem. To help with the messaging capability, the optional variable you define as the exception (ex, in this case) has a Message property you can use. The message is retrieved using ex.Message.

A try block may be exited using the break statement. Be aware any code in the finally block will still be executed even if break is encountered. Once the finally code is executed, program execution continues after the brace closing the try block.

# Example of try block to catch a “file not found” error: try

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
```