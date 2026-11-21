# Perspective

Now that you've completed this chapter, you have the basic skills for developing applications that use single-document or multiple-document interfaces. In addition, you learned how to add menus, toolbars, and help information to an application. With just those skills, you should be able to create applications with professional user interfaces. You should also be able to figure out how to add other enhancements to your interfaces.

# Terms

+   single-document interface (SDI)
+   startup form
+   multiple-document interface (MDI)
+   parent form
+   child form
+   tab
+   page
+   menu
+   menu item
+   toolbar
+   tool tip
+   context-sensitive help

# Exercise 24-1 Create the SDI application

In this exercise, you'll create the SDI version of the Financial Calculations application that's presented in this chapter.

# Open the project and adjust the startup form

+   1. Open the FinancialCalculations project in the C:\C# 2012\Chapter 24\FinancialCalculationsSDI folder. This project contains the beginning of a startup form named frmMain.

+   2. Open the Designer window for the startup form, select the PictureBox control, and note how the Image property in the Properties window is set. Then, delete this setting and note that the image in the PictureBox control is gone. To restore this image, select the Choose Image command from the PictureBox's smart tag menu to open the Select Resource dialog box. Then, find the file named Murach logo in the FinancialCalculationsSDI folder, and complete the dialog boxes.

+   3. Select the text box that contains “Financial Calculations” in a larger than normal font size. Then, click on the plus sign before the Font property in the Properties window, and change the font name to Times New Roman, change the font size to 15, and turn italics on.

# Add existing forms from other projects

+   4. Use the Add Existing Item dialog box to add the frmFutureValue.cs and Validator.cs files in the C:\C# 2012\Chapter 24\FutureValue\FutureValue folder to your project.

+   5. Use the Add Existing Item dialog box to add the frmDepreciation.cs file in the C:\C# 2012\Chapter 24\Depreciation\Depreciation folder to your project.