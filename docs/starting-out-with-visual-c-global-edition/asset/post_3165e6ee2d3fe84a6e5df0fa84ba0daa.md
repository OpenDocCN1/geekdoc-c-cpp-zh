
almost certainly save you time in the future when you have to modify or debug the program. Even large and complex programs can be made easy to read and understand if they have proper comments.

## Using Blank Lines and Indentation to Make Your Code Easier to Read

Programmers commonly use blank lines and indentations in their code to create a sense of visual organization. This is similar to the way that authors visually arrange the text on the pages of a book. Instead of writing each chapter as one long series of sentences, they break the text into paragraphs that are visually separated on the page. This does not change the information in the book, but it makes it easier to read.

For example, in the following code sample, we have inserted a blank line inside the method to visually separate the code into two sets of statements. The blank line is not required, but it makes the code easier for humans to read.

```
private void ShowBackButton_Click(object sender, EventArgs e)
{
    // Make the image of the back of the card visible.
    cardBackPictureBox.Visible = true;

    // Make the image of the face of the card invisible.
    cardFacePictureBox.Visible = false;
}
```

Programmers also use indentation to visually organize code. You may have noticed that in the code editor, all the statements that appear inside a set of braces ({ }) are indented. For example, all the statements inside a namespace are indented, all the statements inside a class are indented, and all the statements inside a method are indented. In fact, Visual Studio is normally set up to automatically indent the code that you write in this fashion.

Although the indentation is not required, it makes your code much easier to read. By indenting the statements inside a method, you visually set them apart. As a result, you can tell at a glance which statements are inside the method. The same is true for classes and namespaces. This practice of indentation is a convention that virtually all programmers follow.

## Checkpoint

- 2.45 What purpose do comments serve?
- 2.46 How are line comments and block comments different?
- 2.47 What should you be careful to remember about the beginning and ending symbols of block comments?
- 2.48 Why do programmers insert blank lines and indentations in their code?

## 2.9 Writing the Code to Close an Application's Form

> CONCEPT: To close an application's form in code, you use the statement this.Close();

All the applications that you created in this chapter's tutorials required the user to click the standard Windows close button (×) to close the application. The standard Windows close button appears in the upper-right corner of almost every window. In many applications, however, you will want to give the user an alternative way to close the application. For example, you might want to create an Exit button that closes the application when it is clicked.

To close an application's form, you execute the following statement:

```
this.Close();
```

Let's look at an example of how this statement can be used. Figure 2-75 shows the form and code from a project named Exit Button Demo. The Button control that you see on the form is named exitButton. In the form's code you can see that we have created a Click event handler for the button. When the user clicks the button, it closes the form, thus closing the application.

## Figure 2-75 A form with an Exit button

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_125_0.png)

## 2.10 Dealing with Syntax Errors

> CONCEPT: The Visual Studio code editor examines each statement as you type it and reports any syntax errors that are found. This allows you to quickly correct syntax errors.

Writing code requires a lot of precision. Even small errors, such as using an uppercase letter where you are supposed to use a lowercase letter or forgetting to end a statement with a semicolon, will prevent an application's code from compiling and executing. Recall from Chapter 1 that these types of mistakes are known as syntax errors.

The Visual Studio code editor does a good job of reporting syntax errors soon after you type them. When you enter a statement into the editor, Visual Studio analyzes it, and if a syntax error is found, it is underlined with a jagged line. Figure 2-76 shows an example. If you hold the mouse cursor over the jagged line, a description of the error will pop up in a ToolTip window. The description usually gives you enough information to determine the cause of the error and how to fix it.

## Figure 2-76 Error underlined

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_126_0.png)

If a syntax error exists in a project's code and you attempt to compile and execute it (by pressing the key on the keyboard, or clicking the Start Debugging button () on the toolbar), you will see the window shown in Figure 2-77, reporting build errors. Click the No button to close the window, and you will see the Error List shown in Figure 2-78.

## Figure 2-77 Window reporting build errors

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_126_1.png)

## Figure 2-78 Error List window

| Code | Description | Project | File | Line | Source |
|---|---|---|---|---|---|
| CS0117 | 'MessageBox' does not contain a definition for 'Show' | Code Demo | Form1.cs | 22 | IntelliSense |

Notice that the Error List window shows a description of the error, the source code file that contains the error, the line number and column number of the error, and the name of the project. If you double-click the error message that is displayed in the Error List window, the code editor will highlight the code that caused the error.

## Checkpoint

- 2.49 What statement do you use to close an application's form in code?
- 2.50 How can you tell that Visual Studio has found a syntax error?
- 2.51 What happens if you hold the mouse cursor over a jagged line in the code editor?
- 2.52 What happens if you attempt to compile and execute a program that contains syntax errors?

## Key Terms

- Alphabetical button
- aspect ratio
- assignment operator
- assignment statement
- AutoSize property
- block comment
- Boolean
- BorderStyle property
- bounding box
- braces
- camelCase
- Categorized button
- Click event
- design time
- dialog box
- documentation comments
- event handler
- Font property
- Form1.cs file
- Hello World
- identifiers
- Image property
- IntelliSense
- Label control
- line comment
- message box
- method call
- namespace
- PictureBox control
- Program.cs file
- run time
- semicolon
- SizeMode property
- sizing handles
- source code file
- string
- TextAlign property
- Visible property

## Review Questions

### Multiple Choice

- 1. A(n) ______ is the thin dotted line that encloses an object in the Designer.
  - a. selection marker
  - b. control binder
  - c. bounding box
  - d. object container

- 2. The small squares that appear on the right edge, bottom edge, and lower-right corner of a form's bounding box are called ______.
  - a. sizing hooks
  - b. form edges
  - c. bounding tags
  - d. sizing handles

- 3. ______ is the name of the blank form that Visual Studio initially creates in a new project.
  - a. Form1
  - b. Main
  - c. New1
  - d. Blank

- 4. A GUI object's appearance and other features are determined by its ______.
  - a. design
  - b. methods
  - c. properties
  - d. controls

- 5. One can click ______ on the menu bar to display a Properties window if it is in Auto Hide mode.
  - a. File
  - b. Project
  - c. View
  - d. Tools

- 6. A namespace is a container that holds _______.
  - a. methods
  - b. names
  - c. spaces
  - d. classes

- 7. The Categorized button is part of the _______.
  - a. Solution Explorer
  - b. View menu
  - c. Properties window
  - d. Toolbox

- 8. The statement `MessageBox.Show("Hello World");` is an example of a(n)
  - a. method call
  - b. namespace
  - c. Click event
  - d. event handler

- 9. _______ is an invalid C# identifier.
  - a. addStudent2016
  - b. 2016addStudent
  - c. Add_Student2016
  - d. Add2016Student

- 10. A(n) _______ marks the end of a programming statement in C#.
  - a. semicolon
  - b. period
  - c. hyphen
  - d. underscore

- 11. A piece of data that is written into a program's code is a(n) _______.
  - a. identifier
  - b. specifier
  - c. keyword
  - d. literal

- 12. The time during which you build the GUI and write the application's code is referred to as _______.
  - a. run time
  - b. design time
  - c. code time
  - d. planning

- 13. The time during which an application is executing is referred to as _______.
  - a. go time
  - b. design time
  - c. execution
  - d. run time

- 14. The default BorderStyle property of a Label control is _______.
  - a. Always
  - b. Fixed3D
