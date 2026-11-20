the Formatter object—the file clients.txt. The format string "%d %s %s %.2f\n" indicates that the current record will be stored as an integer (the account number) followed by a String (the first name), another String (the last name) and a floating-point value (the balance). Each piece of information is separated from the next by a space, and the double value (the balance) is output with two digits to the right of the decimal point (as indicated by the .2 in %.2f). The data in the text file can be viewed with a text editor or retrieved later by a program designed to read the file (Section 17.4.2).

When lines 67–69 execute, if the Formatter object is closed, a FormatterClosedException will be thrown. This exception is handled in lines 77–81. [Note: You can also output data to a text file using class java.io.PrintWriter, which provides the format and printf methods for outputting formatted data.]

Lines 94–98 declare method closeFile, which closes the Formatter and the underlying output file. Line 97 closes the object by simply calling method close. If method close is not called explicitly, the operating system normally will close the file when program execution terminates—this is an example of operating-system "housekeeping." However, you should always explicitly close a file when it's no longer needed.

# Platform-Specific Line-Separator Characters

Lines 67–69 output a line of text followed by a newline (\n). If you use a text editor to open the clients.txt file produced, each record might not display on a separate line. For example, in Notepad (Microsoft Windows), users will see one continuous line of text. This occurs because different platforms use different line-separator characters. On UNIX/Linux/Mac OS X, the line separator is a newline (\n). On Windows, it's a combination of a carriage return and a line feed—represented as \r\n. You can use the %n format specifier in a format control string to output to a platform-specific line separator, thus ensuring that the text file can be opened and viewed correctly in a text editor for the platform on which the file was created. The method System.out.println outputs a platform-specific line separator after its argument. Also, regardless of the line separator used in a text file, a Java program can still recognize the lines of text and read them.

# Class CreateTextFileTest

Figure 17.7 runs the program. Line 8 creates a CreateTextFile object, which is then used to open, add records to and close the file (lines 10–12). The sample data for this application is shown in Fig. 17.8. In the sample execution for this program, the user enters information for five accounts, then enters end-of-file to signal that data entry is complete. The sample execution does not show how the data records actually appear in the file. In the next section, to verify that the file has been created successfully, we present a program that reads the file and prints its contents. Because this is a text file, you can also verify the information simply by opening the file in a text editor.

```
```
// Fig. 17.7: CreateTextFileTest.java
// Testing the CreateTextFile class.

public class CreateTextFileTest
{
```
```