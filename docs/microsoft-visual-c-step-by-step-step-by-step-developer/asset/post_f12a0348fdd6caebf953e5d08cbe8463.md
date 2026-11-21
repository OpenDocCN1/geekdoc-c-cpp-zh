
## Writing while statements

You use a while statement to run a statement repeatedly for as long as some condition is true. The syntax of a while statement is as follows:

```
while ( booleanExpression )
statement
```

The Boolean expression (which must be enclosed in parentheses) is evaluated. If it evaluates to true, the statement runs, and the Boolean expression is evaluated again. If the expression still evaluates to true, the statement is repeated, and the Boolean expression is evaluated yet again. This process continues until the Boolean expression evaluates to false, at which point the while statement exits. Execution then continues with the first statement that follows the while statement.

A while statement shares the following syntactic similarities with an if statement (in fact, the syntax is identical except for the keyword):

- The expression must be a Boolean expression.
- The Boolean expression must be written within parentheses.
- If the Boolean expression evaluates to false when first evaluated, the statement does not run.
- If you want to perform two or more statements under the control of a while statement, you must use braces to group those statements in a block.

Here's a while statement that writes the values 0 through 9 to the console. Note that as soon as the variable i reaches the value 10, the while statement finishes and the code in the statement block does not run:

```
int i = 0;
while (i < 10)
{
    Console.WriteLine(i);
    i++;
}
```

All while statements should terminate at some point. A common beginner's mistake is to forget to include a statement to cause the Boolean expression eventually to evaluate to false and terminate the loop, which results in a program that runs forever. In the example, the statement i++; performs this role.

> Note The variable i in the while loop controls the number of iterations that the loop performs. This is a common idiom, and the variable that performs this role is sometimes called the sentinel variable. You can also create nested loops (one loop inside another). In these cases, it's common to extend this naming pattern to use the letters j, k, and even l as the names of the sentinel variables used to control the iterations in these loops.

Tip. As with `if` statements, it's recommended that you always use a block with a `while` statement, even if the block contains only a single statement. This way, if you decide to add more statements to the body of the `while` construct later, it's clear that you should add them to the block. If you don't do this, only the first statement that immediately follows the Boolean expression in the `while` construct will be executed as part of the loop, resulting in difficult-to-spot bugs such as this:

```
int i = 0;
while (i < 10)
{
    Console.WriteLine(i);
}
    i++;
```

This code iterates forever, displaying an infinite number of zeros, because only the `Console.WriteLine` statement and not the `i++;` statement is executed as part of the `while` construct.

In the following exercise, you'll write a `while` loop to iterate through the contents of a text file one line at a time and write each line to a box in a form.

### To write a while statement

- 1. Using Microsoft Visual Studio 2022, open the **WhileStatement** solution, which is located in the **\Microsoft Press\VCSBS\Chapter 5\WhileStatement\** folder in your **Documents** folder.

- 2. On the **Debug** menu, select **Start Debugging**.

Visual Studio 2022 builds and runs the application. The application is a simple text file viewer that you can use to select a text file and display its contents.

![](img/9e8943a8ec32fe260d556824a524bdf0_167_0.png)

- 3. Select Open File.

The Open dialog opens and displays the files in the Documents folder. (The list of files and folders on your computer might be different from the ones shown here.) You can use this dialog to move to a folder and select a file to display.

![](img/9e8943a8ec32fe260d556824a524bdf0_168_0.png)

- 4. Move to the \Microsoft Press\VCSBS\Chapter 5\WhileStatement\WhileStatement folder in your Documents folder.

- 5. Select the file MainPage.xaml.cs, and then select Open.

The name of the file, MainPage.xaml.cs, appears in the box at the top of the form, but the contents of the file do not appear in the large box. This is because you have not yet implemented the code that reads the contents of the file and displays it. You’ll add this functionality in the following steps.

- 6. Return to Visual Studio 2022 and stop debugging.

- 7. Display the code for the file MainPage.xaml.cs in the Code and Text Editor window and locate the openFileClick method.

This method runs when the user selects the Open button to select a file in the Open dialog. It’s not necessary for you to understand the exact details of how this method works at this point; simply accept that this method prompts the user for a file (using a FileOpenPicker object) and opens the selected file for reading.

The final two statements in the openFileClick method are important, however. They look like this:

```
TextReader reader = new StreamReader(InputStream.AsStreamForRead());
displayData(reader);
```

The first statement declares a TextReader variable called reader. TextReader is a class provided by the .NET libraries. You can use this class to read streams of characters from sources such as files. It's located in the System.IO namespace. This statement makes the data in the file specified by the user in the FileOpenPicker object available to the TextReader object, which can then be used to read the data from the file.

The final statement calls a method named displayData, passing reader as a parameter to this method. The displayData method reads the data by using the reader object and displays it on-screen (or it will do so once you have written the code to accomplish this task).

- 8. Examine the displayData method. It currently looks like this:

  ```
  private void displayData(TextReader reader)
  {
      // TODO: add while loop here
  }
  ```

You can see that, other than the comment, this method is currently empty. This is where you need to add the code to fetch and display the data.

- 9. Replace the // TODO: add while loop here comment with the following statement:

  ```
  source.Text = "";
  ```

The source variable refers to the large box on the form. Setting its Text property to the empty string ("") clears any text that's currently displayed in this box.

- 10. Add the following statement after the previous line that you added to the displayData method:

  ```
  string line = reader.ReadLine();
  ```

This statement declares a string variable called line and calls the reader.ReadLine method to read the first line from the file into this variable. This method returns either the next line of text from the file or a special value called null when there are no more lines to read.

- 11. Add the following statements to the displayData method after the code you have just entered:

  ```
  while (line is not null)
  {
      source.Text += line + '\n';
      line = reader.ReadLine();
  }
  ```

This is a while loop that iterates through the file one line at a time until there are no more lines available.

The Boolean expression at the start of the while loop examines the value in the `line` variable. If it is not null, the body of the loop displays the current line of text by appending it to the Text property of the source box, together with a newline character (`\n`). (The ReadLine method of the TextReader object strips off the newline characters as it reads each line, so the code needs to add it back in again.) The while loop then reads in the next line of text before performing the next iteration. The while loop finishes when there is no more text to read in the file, and the ReadLine method returns a null value.

> Note You can also use `!= null` to test for a null value. However, the expression `is not null` is more readable.

- 12. Type the following statement after the closing brace at the end of the while loop:

  `reader.Dispose();`

  This statement releases the resources associated with the file and closes it. This is good practice because it makes it possible for other applications to use the file and also frees up any memory and other resources used to access the file.

- 13. On the Debug menu, select Start Debugging.

- 14. When the form appears, select Open File.

- 15. In the Open dialog, move to the \Microsoft Press\VCSBS\Chapter 5\WhileStatement\WhileStatement\ folder in your Documents folder, select the file MainPage.xaml.cs, and then select Open.

> Note Don't try to open a file that does not contain text. If you attempt to open an executable program or a graphics file, for example, the application will simply display a text representation of the binary information in the file. If the file is large, it might hang the application, requiring you to terminate it forcibly.
