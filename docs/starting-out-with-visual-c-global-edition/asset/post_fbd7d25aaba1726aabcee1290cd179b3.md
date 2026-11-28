
The simulation of the card being flipped will be accomplished using the following logic:

- When the user clicks the Show the Card Face button, the PictureBox showing the card's back will be made invisible and the PictureBox showing the card's face will be made visible.
- When the user clicks the Show the Card Back button, the PictureBox showing the card's face will be made invisible and the PictureBox showing the card's back will be made visible.

Figure 2-73 The Card Flip application

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_119_0.png)

**Step 1:** Start Visual Studio and begin a new Windows Forms Application project named Card Flip.

**Step 2:** Set up the application's form as shown in Figure 2-74. Notice that the form's Text property is set to Card Flip. The names of the controls are shown in the figure. Use the Properties window to make the property settings shown in Table 2-5. (In particular, note that the cardBackPictureBox control's Visible property is set to True, and the cardFacePictureBox control's Visible property is set to False.)

Figure 2-74 The Card Flip form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_119_1.png)

| Control Name | Control Type | Property Settings |
| :--- | :--- | :--- |
| cardBackPictureBox | PictureBox | Image: Select and import the Backface_Blue.jpg file from the Chap02 folder of the Student Sample Programs. Size: 100, 140 SizeMode: Zoom Visible: True |
| cardFacePictureBox | PictureBox | Image: Select and import the Ace_Spades.jpg file from the Chap02 folder of the Student Sample Programs. Size: 100, 140 SizeMode: Zoom Visible: False |
| showBackButton | Button | Text: Show the Card Back (Manually resize the button to accommodate the text, as shown in Figure 2-74.) |
| showFaceButton | Button | Text: Show the Card Face (Manually resize the button to accommodate the text, as shown in Figure 2-74.) |

Step 3: Once you have the form and its controls set up, you can create the Click event handlers for the Button controls. In the Designer, double-click the showBackButton control. This will open the code editor, and you will see an empty event handler named showBackButton_Click. Write the following statements inside the event handler:

```
cardBackPictureBox.Visible = true;
cardFacePictureBox.Visible = false;
```

Step 4: Switch your view back to the Designer and double-click the showFaceButton control. This will open the code editor, and you will see an empty event handler named showFaceButton_Click. Write the following statements inside the event handler:

```
cardBackPictureBox.Visible = false;
cardFacePictureBox.Visible = true;
```

Step 5: The form's code should now appear as shown in Program 2-3. Remember, the line numbers are shown for reference only and are not part of the code. The lines that appear in boldface are the ones that you typed. Make sure the code you typed appears exactly as shown here. (Don't forget the semicolons!)

# Program 2-3 Completed Form1 code for the Card Flip application

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Card_Flip
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void showBackButton_Click(object sender, EventArgs e)
        {
            cardBackPictureBox.Visible = true;
            cardFacePictureBox.Visible = false;
        }

        private void showFaceButton_Click(object sender, EventArgs e)
        {
            cardBackPictureBox.Visible = false;
            cardFacePictureBox.Visible = true;
        }
    }
}
```

Step 6: Save the project. Then, press the key on the keyboard, or click the Start Debugging button on the toolbar to compile and run the application.

Test the application by clicking the buttons. When you click the Show the Card Face button you should see the card's face (and the back of the card should be invisible). When you click the Show the Card Back button you should see the card's back (and the card's face should be invisible). When you are finished, close the application.

> NOTE: If you typed the statements correctly inside the event handlers, the application should run. If you did not type the statements inside the event handlers correctly, a window will appear reporting build errors. If that happens, click the No button in the window and then correct the code so it appears exactly as previously shown.

> NOTE: In addition to PictureBoxes, many other types of controls have a Visible property. For example, you can make a Label control visible or invisible by setting the value of its Visible property.

## Sequential Execution of Statements

In Tutorial 2-5, the event handlers that you created each contained more than one statement. For example, here is the showBackButton_Click method:

```
private void showBackButton_Click(object sender, EventArgs e)
{
    cardBackPictureBox.Visible = true;
    cardFacePictureBox.Visible = false;
}
```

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

## Checkpoint

- 2.38 What is a PictureBox control used for?
- 2.39 Where is the PictureBox tool located in the Toolbox?
- 2.40 How do you display an image in the PictureBox?
- 2.41 What is the default value of the PictureBox control's SizeMode property?
- 2.42 How does setting the SizeMode property to Zoom affect the image that is to be displayed in the PictureBox control?
- 2.43 How do you create a clickable image?
- 2.44 Does the value of a control's Visible property change how the image appears at run time and design time?

## 2.8 Comments, Blank Lines, and Indentation

> CONCEPT: Comments are brief notes that are placed in a program's source code to explain how parts of the program work. Programmers commonly use blank lines and indentation in program code to give the code visual organization and make it easier to read.

### Comments

Comments are short notes that are placed in different parts of a program, explaining how those parts of the program work. Comments are not intended for the compiler. They are intended for any person who is reading the code and trying to understand what it does.

In C#, there are three types of comments: line comments, block comments, and documentation comments. A line comment appears on one line in a program. You begin a line comment with two forward slashes (//). Everything written after the slashes, to the end of the line, is ignored by the compiler. The following code sample shows how we might use line comments in the showBackButton_Click event handler from Tutorial 2-5. Each line comment explains what the very next line of code does.

```
private void showBackButton_Click(object sender, EventArgs e)
{
    // Make the image of the back of the card visible.
    cardBackPictureBox.Visible = true;
    // Make the image of the face of the card invisible.
    cardFacePictureBox.Visible = false;
}
```

A line comment does not have to occupy an entire line. Anything appearing after the // symbol, to the end of the line, is ignored. So, a comment can appear after an executable statement. The following code sample shows an example.

```
private void showBackButton_Click(object sender, EventArgs e)
{
    cardBackPictureBox.Visible = true; // Show the card back.
    cardFacePictureBox.Visible = false; // Hide the card face.
}
```

A block comment can occupy multiple consecutive lines in a program. A block comment starts with /* (a forward slash followed by an asterisk) and ends with */ (an asterisk followed by a forward slash). Everything between these markers is ignored. The following code sample shows how block comments may be used.

```
/* Click event handler for the showBackButton control.
   This method makes the image of the back of the card
   visible and makes the image of the card's face
   invisible. */
```

```
private void showBackButton_Click(object sender, EventArgs e)
{
    cardBackPictureBox.Visible = true; // Show the card back.
    cardFacePictureBox.Visible = false; // Hide the card face.
}
```

The first five lines in this code sample are a block comment that explains what the showBackButton_Click method does. Block comments make it easier to write long explanations because you do not have to mark every line with a comment symbol.

Remember the following advice when using block comments:

- Be careful not to reverse the beginning symbol (/*) with the ending symbol (*/).
- Do not forget the ending symbol.

Each of these mistakes can be difficult to track down and will prevent the program from compiling correctly.

The third type of comment is known as a documentation comment. Documentation comments are used by professional programmers to embed extensive documentation in a program's source code. Visual Studio can extract information from the documentation comments and generate external documentation files. Single-line documentation comments begin with three forward slashes (///). Block documentation comments begin with /** and end with */. Although documentation comments are useful for professional programmers, we do not use them in this book.

As a beginning programmer, you might resist the idea of writing a lot of comments in your programs. After all, it's a lot more interesting to write code that actually does something; however, it's crucial that you take the extra time to write comments. They will
