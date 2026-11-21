
## The Solution Explorer and Find and Replace dialog box for renaming a form file

![](img/d01353d46586237b3644ce924377c2d1_70_0.png)

![](img/d01353d46586237b3644ce924377c2d1_70_1.png)

## How to rename a file, project, or solution

- You can rename a file, project, or solution by right-clicking on it in the Solution Explorer window and selecting the Rename command from the shortcut menu. Or, you can select the file, project, or solution in the Solution Explorer and then press F2. Then, you can enter the new name for the file, project, or solution.
- Be sure not to change or omit the file extension when you rename a file. Remember too that using a three-letter prefix to indicate the contents of the file (like frm for a form file) makes it easier to tell what each file represents.
- After changing the name of the header file for a form, use the Edit > Find and Replace > Replace in Files command to replace the original file name with the new file name throughout the code for the solution.
- To use the Find and Replace dialog box that's displayed when you choose the Replace in Files command, enter the original form name and the new form name and then click the Find Next button to display the first occurrence of the original text. Click the Replace button to replace that occurrence and display the next occurrence. Or, click the Replace All button to replace all occurrences.
- If you change the name of the header file for a form other than the main form, you should also change the name of the source file for the form.

## How to save a file, project, or solution

- You can use the Save All button in the Standard toolbar or the Save All command in the File menu to save all files and projects in the solution.
- You can use the Save button in the Standard toolbar or the Save command in the File menu to save a file, project, or solution. The files that are saved depend on what's selected in the Solution Explorer window. If a single file is selected, just that file is saved. If a project is selected, the entire project and its solution are saved. And if a solution is selected, the entire solution and all its projects are saved.
- If you try to close a solution that contains modified files, a dialog box is displayed that asks you if you want to save those files.

## Perspective

If you can design the Invoice Total form that's presented in this chapter, you've taken a critical first step toward learning how to develop Windows Forms applications with Visual Studio 2008. Now, the next step is to add the code that makes the form work the way you want it to. That's what you'll learn to do in the next chapter.

## Terms

- template
- label
- text box
- button
- primary control
- property
- tab order
- focus
- access key

## Exercise 2-1 Design the Invoice Total form

This exercise will guide you through the process of starting a new project and developing the user interface for the Invoice Total form shown in this chapter.

## Set the default path and start a new project

- 1. Start Visual Studio. If you want to change the import and export settings to make sure your menus are the same as the ones in this book, use the Tools > Import and Export Settings command described in figure 2-1 to specify the default Visual C++ development settings.
- 2. Use the Tools > Options command to display the Options dialog box as shown in figure 2-1. Then, expand the Projects and Solutions group, select the General category, and change the Visual Studio projects location setting to C:\C++ 2008.
- 3. If the Save New Projects When Created box isn't checked, check it.
- 4. If you want to stop the Start Page from being displayed each time you start Visual Studio, click on Startup within the Environment group. Then, select another option from the At Startup drop-down list.
- 5. If you're interested, take a few minutes to review the other options that are available in this dialog box. Then, close the dialog box.
- 6. Start a new project as shown in figure 2-2. The project should be named InvoiceTotal; it should be stored in the C:\C++ 2008\Chapter 02 folder; and the solution should be stored in its own folder.

## Add controls to the new form and set the properties

- 7. Use the techniques in figure 2-4 to add controls to the form so they have approximately the same sizes and locations as in figure 2-5. But don't worry about the size of the labels, just their locations.
- 8. Select groups of controls and use the buttons in the Layout toolbar to size and align the controls. But here again, let the labels automatically size themselves. Then, size the form so it looks like the one in figure 2-4.
- 9. Use the Properties window to set the properties for the form and its controls so it looks like the form in figure 2-3. These properties are summarized in figure 2-8.

## Test the user interface

- 10. Press F5 to build and run the project. That should display the form in the center of the screen, and it should look like the one in figure 2-3.
- 11. Experiment with the form to see what it can do. When you press the Tab key, notice how the focus moves from one control to another. When you click a button, notice how it indents and then pops back out just like any other Windows button control. Nothing else happens in response to these button clicks, though, because you haven't written the code for them yet. Notice that the Calculate button has a dark outline around it to indicate that its function will be executed if you press the Enter key. (If it doesn't have a dark outline, you haven't set the AcceptButton property of the form to the button.) When you press the Alt key, notice that an underline appears under the s in Subtotal, the first c in Calculate, and the x in Exit to indicate that you can use an access key to work with these controls. (If the underlines don't show, you haven't entered the Text properties correctly.)
- 12. If you notice that some of the properties are set incorrectly, click the Close button in the upper right corner of the form to close the form. Then, make the necessary changes and run the project again. When you're satisfied that the form is working right, close the form to return to the Form Designer.

## Experiment with the properties for the form and its controls

- 13. In the Form Designer, click on the form so it is selected. Then, if necessary, adjust the Properties window so you can see the description for each property. To do that, drag the bottom boundary of the window up.
- 14. Click on the Categorized button at the top of the Properties window to display the properties by category. Then, review the properties in the Appearance, Behavior, Layout, and Window Style categories. Although you won't understand all of the descriptions, you should understand some of them.
- 15. In the Window Style category, change the settings for the MaximizeBox and MinimizeBox to False to see how that changes the form. Then, to undo that change, click on the Undo button in the Standard toolbar or press Ctrl+Z.
- 16. Click on the first text box and review the Appearance, Behavior, and Layout properties for that control. Then, repeat this process for one of the labels and one of the buttons. Here again, you won't understand all of the descriptions, but you should understand some of them.
- 17. Select all four of the labels, click on the plus sign before the Font property in the Appearance group, and change the Bold setting to True to see how that changes the form. Then, undo that change.

## Change the name of the form file and the code that refers to it

- 18. Use the Solution Explorer as described in figure 2-9 to change the name of the header file for the main form from Form1.h to frmInvoiceTotal.h.
- 19. Use the Replace in Files command as described in figure 2-9 to modify any of the code that's been generated for the form so it refers to the form by the new name.

## Close the project and exit from Visual Studio

- 20. Use the File > Close Solution command to close the project. If you've made any changes to the project since the last time you tested it, a dialog box is displayed that asks whether you want to save the changes that you made. If you want to save those changes, click Yes.
- 21. Use the File > Exit command to exit from Visual Studio.
