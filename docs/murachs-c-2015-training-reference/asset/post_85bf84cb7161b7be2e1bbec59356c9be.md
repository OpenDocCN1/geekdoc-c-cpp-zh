
## The property settings for the form

| Default name | Property | Setting |
| :--- | :--- | :--- |
| Form1 | Text | Invoice Total |
| | AcceptButton | btnCalculate |
| | CancelButton | btnExit |
| | StartPosition | CenterScreen |

## The property settings for the controls

| Default name | Property | Setting |
| :--- | :--- | :--- |
| label1 | Text | &Subtotal: |
| | TextAlign | MiddleLeft |
| | TabIndex | 0 |
| label2 | Text | Discount percent: |
| | TextAlign | MiddleLeft |
| label3 | Text | Discount amount: |
| | TextAlign | MiddleLeft |
| label4 | Text | Total: |
| | TextAlign | MiddleLeft |
| textBox1 | Name | txtSubtotal |
| | TabIndex | 1 |
| textBox2 | Name | txtDiscountPercent |
| | ReadOnly | True |
| | TabStop | False |
| textBox3 | Name | txtDiscountAmount |
| | ReadOnly | True |
| | TabStop | False |
| textBox4 | Name | txtTotal |
| | ReadOnly | True |
| | TabStop | False |
| button1 | Name | btnCalculate |
| | Text | &Calculate |
| | TabIndex | 2 |
| button2 | Name | btnExit |
| | Text | E&xit |
| | TabIndex | 3 |

## Note

- To provide an access key for the Subtotal text box, you can set the TabIndex and Text properties for the Subtotal label as shown above.

## How to name and save the files of a project

When you're working on a project, you may want to change the names of some of the files from their defaults. Then, you'll want to save the files with their new names.

### How to name the files of a project

You may have noticed throughout this chapter that I didn't change the default name of the form (Form1.cs) that was added to the Invoice Total project when the project was created. In practice, though, you usually change the name of this form so it's more descriptive. For example, figure 2-9 shows how to use the Solution Explorer to change the name of the form file to frmInvoiceTotal.cs. When you do that, Visual Studio will also change the File Name property for the form from Form1 to frmInvoiceTotal, and it will ask you if you want modify any references to the form.

You may also want to change the name of the project or solution. For example, if you accepted the default project name when you started the project (WindowsApplication1.proj), you may want to change it to something more meaningful. Or, you may want to change the name of the solution so it's different from the project name. If so, you can use the technique presented in this figure to do that too.

By default, the name of the assembly that's created for a project and the name of the namespace that contains the project are the same as the project name. Unfortunately, if you change the project name, the assembly and namespace names aren't automatically changed. To change these names, you can use the Application tab of the Project Properties window as described in this figure.

### How to save the files of a project

Figure 2-9 also describes how to save the files of a project. Because Visual Studio saves any changes you make to the files in a project when you build the project, you won't usually need to save them explicitly. However, it's easy to do if you need to.

Notice in this figure that two factors determine which files are saved: what's selected in the Solution Explorer and the command you use to perform the save operation. If, for example, a single file is selected, you can use the Save command to save just that file, and you can use the Save All command to save the file along with the project and solution that contain the file. In contrast, if a project is selected in the Solution Explorer, the Save command causes the entire project to be saved, and the Save All command causes the entire solution to be saved.

If you haven't saved all of your recent changes when you close a project, Visual Studio will ask whether you want to save them. As a result, you don't need to worry that your changes will be lost.

## The Solution Explorer as a form file is being renamed

![](img/71238040e6ebdb807ff663de9d2d2b61_78_0.png)

## How to rename a file, project, or solution

- You can rename a file, project, or solution by right-clicking on it in the Solution Explorer window and selecting the Rename command from the shortcut menu. Or, you can select the file, project, or solution in the Solution Explorer and press F2. Then, you can enter the new name for the file, project, or solution.
- Be sure not to change or omit the file extension when you rename a file. Remember too that using a three-letter prefix to indicate the contents of the file (like frm for a form file) makes it easier to tell what each file represents.
- When you change the name of a file, Visual Studio also changes the File Name property for the form. It also asks you if you want to change all references to the file, which is usually what you want.
- If you change the name of a project, you may also want to change the name of the assembly that's created for the project and the name of the namespace that contains the project. To do that, you can use the Project→ProjectName Properties command to display the Project Properties window. Then, you can change the names in the Assembly Name and Default Namespace text boxes on the Application tab.

## How to save a file, project, or solution

- You can use the Save All button in the Standard toolbar or the Save All command in the File menu to save all files and projects in the solution.
- You can use the Save button in the Standard toolbar or the Save command in the File menu to save a file, project, or solution. The files that are saved depend on what's selected in the Solution Explorer window. If a single file is selected, just that file is saved. If a project is selected, the entire project and its solution are saved. And if a solution is selected, the entire solution and all its projects are saved.
- If you try to close a solution that contains modified files, a dialog box is displayed that asks you if you want to save those files.

## Perspective

If you can design the Invoice Total form that's presented in this chapter, you've taken a critical first step toward learning how to develop Windows Forms applications with Visual Studio 2015. The next step is to add the code that makes the form work the way you want it to, and that's what you'll learn to do in the next chapter.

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

- 1. Start Visual Studio. If you want to change the import and export settings to make sure your menus are the same as the ones in this book, use the Tools→Import and Export Settings command described in figure 2-1 to specify the default Visual C# development settings.
- 2. Use the Tools→Options command to display the Options dialog box as shown in figure 2-1. Then, expand the Projects and Solutions group, select the General category, and change the projects location setting to C:\C# 2015.
- 3. If the Save New Projects When Created box and the Always Show Solution box aren't checked, check them.
- 4. If you want to stop the Start Page from being displayed each time you start Visual Studio, click on the Startup category within the Environment group. Then, select another option from the At Startup drop-down list.
- 5. If you're interested, take a few minutes to review the other options that are available in this dialog box. Then, close the dialog box.
- 6. Start a new project as shown in figure 2-2. The project should be named InvoiceTotal, it should be stored in the C:\C# 2015\Chapter 02 folder, and the solution should be stored in its own folder.

## Add controls to the new form and set the properties

- 7. Use the techniques in figure 2-4 to add controls to the form so they have approximately the same sizes and locations as in figure 2-5. But don't worry about the size of the labels, just their locations.
