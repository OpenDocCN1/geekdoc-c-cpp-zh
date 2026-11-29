
![](img/0bb58a0bf8cd9ce396869b1f2d921360_95_0.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_95_1.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_95_2.png)

## Step 13: Running the Project

Recall that up to this point we have been working in the IDE design mode (that is, the app being created is not executing). In run mode, the app is executing, and you can interact with only a few IDE features—features that are not available are disabled (grayed out). Select Debug > Start Debugging to execute the app (or press F5 key). The IDE enters run mode and displays “(Running)” next to the app’s name in the IDE’s title bar. Figure 2.35 shows the running app, which appears in its own window outside the IDE.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_96_0.png)

Fig. 2.35 | IDE in run mode, with the running app in the foreground.

## Step 14: Terminating the App

You can terminate the app by clicking its close box

![](img/0bb58a0bf8cd9ce396869b1f2d921360_96_1.png)

in the top-right corner of the running app’s window. This action stops the app’s execution and returns the IDE to design mode. You also can select Debug > Stop Debugging to terminate the app.

## 2.7 Wrap-Up

In this chapter, we introduced key features of the Visual Studio IDE. You visually designed a working Visual C# app without writing any code. Visual C# app development is a mixture of the two styles—visual app development allows you to develop GUIs easily and avoid tedious GUI programming and “conventional” programming (which we introduce in Chapter 3) allows you to specify the behavior of your apps.

You created a Visual C# Windows Forms app with one Form. You worked with the IDE’s Solution Explorer, Toolbox and Properties windows, which are essential to developing Visual C# apps. We also demonstrated context-sensitive help, which displays help topics related to selected controls or text.

You used visual application development to design an app’s GUI by adding a Label and a PictureBox control onto a Form. You used the Properties window to set a Form’s Text and BackColor properties. You learned that Label controls display text and that PictureBoxes display images. You displayed text in a Label and added an image to a PictureBox. You also worked with the Label’s AutoSize, TextAlign and Font properties and the PictureBox’s Image and SizeMode properties.

In the next chapter, we discuss “nonvisual,” or “conventional,” programming—you’ll create your first apps with C# code that you write, instead of having Visual Studio write the code. You’ll learn memory concepts and write code that displays information on the screen, receives inputs from the user at the keyboard, performs arithmetic operations and makes decisions.

## 2.8 Web Resources

Please take a moment to visit each of these sites.
https://www.visualstudio.com/
The home page for Microsoft Visual Studio. The site includes news, documentation, downloads and other resources.
https://social.msdn.microsoft.com/Forums/vstudio/en-US/home?forum=csharpgeneral
This site provides access to the Microsoft Visual C# forums, which you can use to ask your Visual C# language and IDE questions answered.
https://msdn.microsoft.com/magazine/default.aspx
This is the Microsoft Developer Network Magazine site. This site provides articles and code on many Visual C# and .NET app development topics. There is also an archive of past issues.
http://stackoverflow.com/
In addition to the Microsoft forums, StackOverflow is an excellent site for getting your programming questions answered for most programming languages and technologies.

## Summary

## Section 2.1 Introduction

- Visual Studio is Microsoft’s Integrated Development Environment (IDE) for creating, running and debugging apps written in a variety of .NET programming languages.
- Creating simple apps by dragging and dropping predefined building blocks into place is called visual app development.

## Section 2.2 Overview of the Visual Studio Community 2015 IDE

- The Start Page contains links to Visual Studio IDE resources and web-based resources.
- A project is a group of related files that compose an app.
- Visual Studio organizes apps into projects and solutions. A solution may contain one or more projects.
- Dialogs are windows that facilitate user–computer communication.
- Visual Studio provides templates for the project types you can create.
- A Form represents the main window of the Windows Forms app that you’re creating.
- Collectively, the form and controls constitute the app’s graphical user interface (GUI), which is the visual part of the app with which the user interacts.

## Section 2.3 Menu Bar and Toolbar

- Commands for managing the IDE and for developing, maintaining and executing apps are contained in the menus, which are located on the menu bar.
- Menus contain groups of commands (menu items) that, when selected, cause the IDE to perform actions (for example, open a window, save a file, print a file and execute an app).
- Tool tips help you become familiar with the IDE’s features.

## Section 2.4 Navigating the Visual Studio IDE

- The Solution Explorer window lists all the files in the solution.
- The Toolbox contains controls for customizing Forms.
- By using visual app development, you can place predefined controls onto the Form instead of writing the code yourself.
- Clicking an auto-hidden window’s name opens that window. Clicking the name again hides it. To “pin down” a window (that is, to disable auto-hide), click its pin icon.
- The Properties window displays the properties for a Form, control or file (in Design view). Properties are information about a Form or control, such as size, color and position. The Properties window allows you to modify Forms and controls visually, without writing code.
- Each control has its own set of properties. The left column of the Properties window shows the property names and the right column displays the property values. This window’s toolbar contains options for organizing properties alphabetically when the Alphabetical icon is selected or categorically (for example, Appearance, Behavior, Design) when the Categorized icon is selected.

## Section 2.5 Help Menu and Context-Sensitive Help

- Extensive help documentation is available via the Help menu.
- Context-sensitive help brings up a list of relevant help articles. To use context-sensitive help, select an item and press the F1 key.

## Section 2.6 Visual Programming: Creating a Simple App that Displays Text and an Image

- Visual C# app development usually involves a combination of writing a portion of the app code and having Visual Studio generate the remaining code.
- The text that appears at the top of the Form (the title bar) is specified in the Form’s Text property.
- To resize the Form, click and drag one of the Form’s enabled sizing handles (the small squares around the Form). Enabled sizing handles appear as white boxes.
- The BackColor property specifies the background color of a Form. The Form’s background color is the default background color for any controls added to the form.
- Double clicking any Toolbox control icon places a control of that type on the Form. Alternatively, you can drag and drop controls from the Toolbox to the Form.
- The Label’s Text property determines the text (if any) that the Label displays. The Form and label each have their own Text property.
- A property’s ellipsis button, when clicked, displays a dialog containing additional options.
- In the Font dialog, you can select the font for text in your user interface.
- The TextAlign property determines how the text is aligned within a Label’s boundaries.
- The PictureBox control displays images. The Image property specifies the image to display.
- An app that is in design mode is not executing.
- In run mode, the app is executing—you can interact with only a few IDE features.
- When designing an app visually, the name of the Visual C# file appears in the project tab, followed by [Design].
- Terminate an app’s execution by clicking its close box.
