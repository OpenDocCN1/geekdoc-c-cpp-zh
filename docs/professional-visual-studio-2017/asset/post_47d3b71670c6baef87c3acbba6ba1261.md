
allowing the editor space to use the maximum screen real estate. Selecting the Dock as Tabbed Document option makes the tool window into an additional tab in the editor space. In Chapter 4, “The Visual Studio Workspace,” you’ll learn how to effectively manage the workspace by docking tool windows.

## Developing, Building, Debugging, and Deploying Your First Application

Now that you have seen an overview of the Visual Studio 2017 IDE, this section walks you through creating a simple application that demonstrates working with some of these components. This is, of course, the mandatory “Hello World” sample that every developer needs to know, and it can be done in either Visual Basic .NET, or C#, depending on what you feel more comfortable with.

- 1. Start by selecting File > New > Project. This opens the New Project dialog, as shown in Figure 1-10. There is a tree on the left side of the dialog for grouping templates based on language and technology. And there is also a search box in the top-right corner. The right pane of this dialog displays additional information about the project template you have selected. Lastly, you can select the version of the .NET Framework that the application will target using the drop-down at the top of the dialog. Select WPF Application from the Templates area (this item exists under the root Visual Basic and Visual C# nodes, or under the subnode Windows) and set the Name to GettingStarted before selecting OK. This creates a new WPF application project, which includes a single startup window and is contained within a Chapter 1 solution, as shown in the Solution Explorer window of Figure 1-11. This startup window has automatically opened in the visual designer, giving you an approximate graphical representation of what the window will look like when you run the application. The Properties tool window is collapsed and sits on the right side of the windows.

![](img/4b094f2fedf2a850ca45ab75a3c83389_62_0.png)

### FIGURE 1-10

![](img/4b094f2fedf2a850ca45ab75a3c83389_62_1.png)

### FIGURE 1-11

- 2. Click the collapsed Toolbox window, which appears on the left side of the screen. This causes the Toolbox to expand. Then click on the pin icon, which keeps the tool window open. To add controls to the window in the GettingStarted project, select the appropriate items from the Toolbox and drag them onto the form. Alternatively, you can double-click the item, and Visual Studio automatically adds them to the window.

- 3. Add a button and textbox to the form so that the layout looks similar to the one shown in Figure 1-12. Select the textbox, and select the Properties tool window. (You can press F4 to automatically open the Properties tool window.) Change the name of the control (found at the top of the Properties tool window) to txtSayHello. Repeat for the Button control, naming it btnSayHello and setting the Content property to Say Hello!

![](img/4b094f2fedf2a850ca45ab75a3c83389_63_0.png)

### FIGURE 1-12

You can quickly locate a property by typing its name into the search field located beneath the Name field. In Figure 1-12 Content has been entered to reduce the list of Properties so that it's easier to locate the Content property.

After you add controls to the window, the tab is updated with an asterisk (*) after the text to indicate that there are unsaved changes to that particular item. If you attempt to close this item while changes are pending, you are asked if you want to save the changes. When you build the application, any unsaved files are automatically saved as part of the build process.

NOTE
One thing to be aware of is that some files, such as the solution file, are modified when you make changes within Visual Studio 2017 without your being given any indication that they have changed. If you try to exit the application or close the solution, you are still prompted to save these changes.

- 4. Deselect all controls (you can click an empty spot on the screen to do this), and then double-click the button. This not only opens the code editor with the code-behind file for this form, it also creates and wires up an event handler for the click event on the button. Figure 1-13 shows the code window after a single line has been added to echo the message to the user.

![](img/4b094f2fedf2a850ca45ab75a3c83389_65_0.png)

### FIGURE 1-13

- 5. Before you build and execute your application, place the cursor somewhere on the line containing `MessageBox.Show` and press F9. This sets a breakpoint; when you run the application by pressing F5 and then click the “Say Hello!” button, the execution halts at this line. Figure 1-14 illustrates this breakpoint being reached. The data tip, which appears when the mouse hovers over the line, shows the contents of the `txtSayHello.Text` property.

![](img/4b094f2fedf2a850ca45ab75a3c83389_66_0.png)

### FIGURE 1-14

The layout of Visual Studio in Figure 1-14 is significantly different from the previous screenshots because a number of tool windows are visible in the lower half of the screen, and command bars are visible at the top. Also, the status bar at the bottom of the IDE is orange, as opposed to the blue that appears when in design mode. When you stop running or debugging your application, Visual Studio returns to the previous layout. Visual Studio 2017 maintains two separate layouts: design time and run time. Menus, toolbars, and various windows have default layouts for when you edit a project, whereas a different setup is defined for when a project is executed and debugged. You can modify each of these layouts to suit your own style, and Visual Studio 2017 remembers them.

- 6. You need to deploy your application. Whether you build a rich client application using Windows Forms or WPF, or a web application using IIS, Azure, Node.js, or any of a number of other technologies, Visual Studio 2017 has the capability to publish your application. Double-click the Properties node in Solution Explorer, and select the Publish node to display the options for publishing your application, as shown in Figure 1-15. In Figure 1-15, the publishing folder has been set to a local path (by default, the path is relative to the directory in which the project is found), but you can specify a network folder, an Internet Information Services (IIS) folder, or an FTP site instead. After you specify where you want to publish to, clicking Publish Now publishes your application to that location.

![](img/4b094f2fedf2a850ca45ab75a3c83389_67_0.png)

### FIGURE 1-15

## SUMMARY

You've seen how the various components of Visual Studio 2017 work together to build an application. The following list outlines the typical process of creating a solution:

- 1. Use the File menu to create a solution.
- 2. Use the Solution Explorer to locate the window that needs editing, and double-click the item to show it in the main workspace area.
- 3. Drag the necessary components onto the window from the Toolbox.
- 4. Select the window and each component in turn, and edit the properties in the Properties window.
- 5. Double-click the window or a control to access the code behind the component's graphical interface.
- 6. Use the main workspace area to write code and design the graphical interface, switching between the two via the tabs at the top of the area.
- 7. Use the toolbars to start the program.
- 8. If errors occur, review them in the Error List and Output windows.
- 9. Save the project using either toolbar or menu commands, and exit Visual Studio 2017.

In subsequent chapters, you'll learn how to customize the IDE to more closely fit your own working style. You'll also see how Visual Studio 2017 takes a lot of the guesswork out of the application development process and a number of best practices for working with Visual Studio 2017 that you can reuse as a developer.

## 2 The Solution Explorer, Toolbox, and Properties

### WHAT'S IN THIS CHAPTER?

- Arranging files with the Solution Explorer
- Adding projects, items, and references to your solution
- Working with the Properties tool window
- Including your own properties in the Properties tool window

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter can be found at www.wrox.com by searching for this book's ISBN number (978-1-119-40458-3). The code and any related support files are located in their own folder for this chapter.

In Chapter 1, “A Quick Tour,” you briefly saw and interacted with a number of the components that make up the Visual Studio 2017 IDE. Now you get an opportunity to work with three of the most commonly used tool windows: the Solution Explorer, the Toolbox, and Properties.

Throughout this and other chapters you see references to keyboard shortcuts, such as Ctrl+S. In these cases, we assume the use of the general development settings, as shown in Chapter 1. Other profiles may have different key combinations. And, as you will see in upcoming chapters, you can use the Quick Launch area to get to commands regardless of the development settings that you use.

### THE SOLUTION EXPLORER
