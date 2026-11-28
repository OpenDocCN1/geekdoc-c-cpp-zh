This method has two assignment statements. When the method executes, the statements in the method execute in the order that they appear, from the beginning of the method to the end of the method. This statement executes first:

```
cardBackPictureBox.Visible = true;
```

Then this statement executes:

```
cardFacePictureBox.Visible = false;
```

When the application is running, however, you can't really tell that the statements are executing in this order simply by watching the action take place on the screen. When you click the showBackButton control, the Click event handler executes so quickly that it appears as though both statements execute simultaneously. It's important for you to understand, however, that the statements execute one at a time, in the order that they appear in the method.

In this particular method, it doesn't really matter which assignment statement is written first. If we reverse the order of the statements, we will not be able to see the difference on the screen because the application executes so quickly. In most applications, however, the order in which you write the statements in the event handlers is critically important. In Chapter 3 you will start writing event handlers that perform several steps, and in most cases, the steps must be performed in a specific order. Otherwise, the program will not produce the correct results.

# Checkpoint

+   2.38 What is a PictureBox control used for?
+   2.39 Where is the PictureBox tool located in the Toolbox?
+   2.40 How do you display an image in the PictureBox?
+   2.41 What is the default value of the PictureBox control's SizeMode property?
+   2.42 How does setting the SizeMode property to Zoom affect the image that is to be displayed in the PictureBox control?
+   2.43 How do you create a clickable image?
+   2.44 Does the value of a control's Visible property change how the image appears at run time and design time?

# 2.8 Comments, Blank Lines, and Indentation

> CONCEPT: Comments are brief notes that are placed in a program's source code to explain how parts of the program work. Programmers commonly use blank lines and indentation in program code to give the code visual organization and make it easier to read.

# Comments

Comments are short notes that are placed in different parts of a program, explaining how those parts of the program work. Comments are not intended for the compiler. They are intended for any person who is reading the code and trying to understand what it does.

In C#, there are three types of comments: line comments, block comments, and documentation comments. A line comment appears on one line in a program. You begin a line