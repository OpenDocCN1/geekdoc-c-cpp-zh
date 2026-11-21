
- b. Using the `Employee` class created in Exercise 5a, write an application that creates an array of five `Employee`s. Prompt the user for values for each field for each `Employee`. If the user enters improper or invalid data, handle any exceptions that are thrown by setting the `Employee`’s ID number to 999 and the `Employee`’s pay rate to the $6.00 minimum. At the end of the program, display all the entered, and possibly corrected, records. Save the file as **EmployeeExceptionDemo2.cs**.

- 6. a. The Peterman Publishing Company has decided that no published book should cost more than 10 cents per page. Create a `BookException` class whose constructor requires three arguments: a string `Book` title, a `double` price, and an `int` number of pages. Create an error message that is passed to the `Exception` class constructor for the `Message` property when a `Book` does not meet the price-to-pages ratio. For example, an error message might be:

For Goodnight Moon, ratio is invalid.
...Price is $12.99 for 25 pages.

Create a `Book` class that contains fields for title, author, price, and number of pages. Include properties for each field. Throw a `BookException` if a client program tries to construct a `Book` object for which the price is more than 10 cents per page. Create a program that creates at least four `Book` objects—some where the ratio is acceptable and others where it is not. Catch any thrown exceptions and display the `BookException` Message. Save the file as **BookExceptionDemo.cs**.

- b. Using the `Book` class created in Exercise 6a, write an application that creates an array of five `Book`s. Prompt the user for values for each `Book`. To handle any exceptions that are thrown because of improper or invalid data entered by the user, set the `Book`’s price to the maximum 10 cents per page. At the end of the program, display all the entered, and possibly corrected, records. Save the file as **BookExceptionDemo2.cs**.

## DEBUGGING EXERCISES

Each of the following files in the Chapter 09 folder on your Student Disk has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file using the same filename preceded with `Fixed`. For example, DebugNine1.cs will become FixedDebugNine1.cs.

- a. DebugNine1.cs
- b. DebugNine2.cs
- c. DebugNine3.cs
- d. DebugNine4.cs

## UP FOR DISCUSSION

- 1. What do the terms syntactic sugar and syntactic salt mean? From your knowledge of the C# programming language, list as many syntactic sugar and salt features as you can.

- 2. Have you ever been victimized by a computer error? For example, were you ever incorrectly denied credit, billed for something you did not purchase, or assigned an incorrect grade in a course? How did you resolve the problem? On the Web, find the most outrageous story you can involving a computer error.

- 3. Search the Web for information about educational video games in which historical simulations are presented in an effort to teach students about history. For example, Civilization IV is a game in which players control a society as it progresses through time. Do you believe such games are useful to history students? Does the knowledge gained warrant the hours it takes to master the games? Do the makers of the games have any obligations to present history factually? Do they have a right to penalize players who choose options of which the game writers disapprove (such as using nuclear weapons or allowing slavery)? Do game creators have the right to create characters who possess negative stereotypical traits—for example, a person of a specific nationality portrayed as being stupid, weak, or evil? Would you like to take a history course that uses such games?

## 10 USING GUI OBJECTS AND THE VISUAL STUDIO IDE

In this chapter you will:

- Create a MessageBox
- Add functionality to MessageBox buttons
- Create a Form
- Create a Form that is a program's main window
- Place a Button on a Window
- Use the Visual Studio IDE to design a Form
- Learn about the code created by the IDE
- Add functionality to a Button on a Form
- Use Visual Studio Help

Using the knowledge you have gained so far in this book, you can write many useful C# applications that can accept input, produce output, perform arithmetic, make decisions, handle exceptions, and so on. You also can create classes and instantiate objects from those classes by using the fundamental object-oriented principles of encapsulation, polymorphism, and inheritance. You can create a virtually infinite number of applications that will solve users’ problems and provide services for them.

> NOTE GUI is pronounced “gooey”

Unfortunately, your applications look dull. When you execute the programs you have written so far, input is accepted from a lackluster command prompt, and output is displayed in the same way. Most modern applications, and certainly most programs you have used on the Internet, use visually pleasing graphic objects to interact with users. These graphical user interface (GUI) objects include the buttons, check boxes, and toolbars you are used to controlling with a mouse when you interact with Windows-type programs. You can apply everything you have learned about C# classes and methods to the GUI objects that are built into the .NET environment so you can use Visual Studio to create your own interactive GUI applications.

The programs you have written have also been relatively small. When you start to use graphical objects in your programs, the program size quickly can become daunting. So far, you may have been using a simple text editor, such as Notepad, to write your C# programs. If so, it is time to explore the tools in the Visual Studio integrated development environment (IDE). These tools automatically create much of the code you need to develop appealing and attention-grabbing GUI programs. Of course, if you do not understand the C# code that the tools create, you cannot say you have mastered the C# programming language. In this chapter, you will build some graphical objects “by hand.” Then, after you understand the details, you will create the same objects by using the IDE.

### CREATING A MessageBox

A MessageBox is a GUI object that can contain text, buttons, and symbols that inform and instruct a user. You cannot create a new instance of the MessageBox class because its constructor is not public. Instead, you use the static class method Show() to display a MessageBox. The MessageBox class contains 12 overloaded versions of the Show() method; the simplest version accepts a string argument that is displayed within the MessageBox. Figure 10-1 shows a program that uses the MessageBox.Show() method with the string argument “Hello!”. The program must contain the statement using System.Windows.Forms; to include the MessageBox class. Figure 10-2 shows the output.

> NOTE You could remove the statement using System.Windows.Forms; from the program in Figure 10-1 and change the Show() statement to its full version: System.Windows.Forms.MessageBox.Show(“Hello!”). You first learned about the using statement in Chapter 1 when you shortened System.Console.Out.WriteLine() to Console.WriteLine().

TIP Including the statement that uses the System.Windows.Forms namespace provides you with access to many Form features in addition to the MessageBox. You will use many of these features as you work through the exercises in the next few chapters.

```csharp
using System;
using System.Windows.Forms;
public class MessageBox1
{
    public static void Main()
    {
        MessageBox.Show("Hello!");
    }
}
```

Figure 10-1 Program that displays a MessageBox

![](img/eb7f478c8faf5839c481ed4df6f56c8b_444_0.png)

Figure 10-2 Output of MessageBox1 program

The MessageBox in Figure 10-2 is similar to those you have used in many Windows programs. It contains a title bar at the top, a Close button in the upper-right corner, the message "Hello!", and an OK button. When the user clicks either the Close button or the OK button, the MessageBox disappears. Because the .NET framework contains the MessageBox class, you do not have to design these standard MessageBox features and capabilities yourself when you write a program. Instead, you can simply use the MessageBox class and concentrate on the message you want to convey within the MessageBox. Besides saving development time, the built-in MessageBox makes your programs look and feel like others your users usually see.

Besides a string, you can pass additional arguments to the MessageBox.Show() method. You pass these arguments when you want to display a caption in a MessageBox's title bar or
