
## Figure 2-55 Setting the TextAlign property

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_103_0.png)

calculation at a specific location on the form. Using a Label control to display the output would be an ideal solution. Here are the general steps that you would follow:

- **Step 1:** While creating the application's GUI, you place a Label control on the form at the location where you want the result to be displayed. Then, in the Properties window, you erase the contents of the Label control's Text property. Because the control's Text property is empty, the control will not initially display anything when the application runs.

- **Step 2:** In the application's code, you write the necessary statements to perform the calculation and then you store the result in the Label control's Text property. This causes the result to be displayed on the form in the Label control.

> **NOTE:** We do not discuss calculations until Chapter 3, so in this chapter we look at examples that display nonmathematical data as output in Label controls.

In code, you use an assignment statement to store a value in a control's property. For example, suppose you have created a Label control and named it outputLabel. The following assignment statement stores the string “Thank you very much” in the control's Text property.

```
outputLabel.Text = "Thank you very much";
```

The equal sign (=) is known as the assignment operator. It assigns the value that appears on its right side to the item that appears on its left side. In this example, the item on the left side of the assignment operator is the expression outputLabel.Text. This is simply the outputLabel control's Text property. The value on the right side of the assignment operator is the string “Thank you very much”. When this statement executes, the string “Thank you very much” is assigned to the outputLabel control's Text property. When this statement executes, the text Thank you very much is displayed in the Label control.

> **WARNING!** When writing assignment statements, remember that the item receiving the value must be on the left side of the = operator. The following statement, for example, is wrong and will cause an error when you compile the program: “Thank you very much” = outputLabel; ← ERROR!

> **NOTE:** The standard notation for referring to a control's property in code is:
> `ControlName.PropertyName`

Let's look at an example application that uses a Label control to display output. Make sure you have downloaded the student sample programs from the book's companion Web site (at www.pearsonglobaleditions.com/Gaddis). In the Chap02 folder, you will find a project named Presidential Trivia. The purpose of the application is to display a trivia question about a former U.S. president. When the user clicks a button, the answer to the trivia question is displayed on the form. The project form appears as shown in Figure 2-56.

## Figure 2-56 Presidential Trivia form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_104_0.png)

As shown in the figure, the form has the three controls:

- A Label control named questionLabel. This label displays the trivia question.
- A Label control named answerLabel. This label initially appears empty, but will be used to display the answer to the trivia question.
- A Button control named showAnswerButton. When the user clicks this button, the answer to the trivia question is displayed.

Table 2-2 lists the property settings for each control of which you should take note.

## Table 2-2 Control property settings

| Control Name | Control Type | Property Settings |
|---|---|---|
| question_label | Label | AutoSize: False<br>BorderStyle: None<br>Font: Microsoft Sans Serif (Style: Regular, Size: 10 point)<br>Text: What former U.S. president is known for going on an African safari?<br>TextAlign: MiddleCenter |
| answer_label | Label | AutoSize: False<br>BorderStyle: FixedSingle<br>Font: Microsoft Sans Serif (Style: Bold, Size: 10 point)<br>Text: (The contents of the Text property have been erased.)<br>TextAlign: MiddleCenter |
| showAnswerButton | Button | Size: 110, 23<br>Text: Show the Answer |

If we open the Form1.cs file in the code editor, we see the code shown in Figure 2-57. (To open the file in the code window, right-click Form1.cs in the Solution Explorer and then select View Code.) Notice the method named showAnswerButton_Click.

## Figure 2-57 Form1.cs code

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

namespace PresidentialTrivia
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void showAnswerButton_Click(object sender, EventArgs e)
        {
            answerLabel.Text = "Theodore Roosevelt";
        }
    }
}
```

This is the Click event handler for the showAnswerButton control. It contains the following statement:

`answerLabel.Text = "Theodore Roosevelt";`

When this statement executes, it assigns the string “Theodore Roosevelt” to the answerLabel control's Text property. As a result, Theodore Roosevelt is displayed in the Label control.

When you run the application, the form appears as shown on the left in Figure 2-58. Click the Show the Answer button and the answer to the trivia question appears as shown on the right in the figure.

## Figure 2-58 The Presidential Trivia application running

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_105_0.png)

## The Text Property Accepts Strings Only

It is important to point out that the Label control's Text property can accept strings only. You cannot assign a number to the Text property. For example, let's assume that an application has a Label control named resultLabel. The following statement will cause an error because it is attempting to store the number 5 in the resultLabel control's Text property:

```
resultLabel.Text = 5; <-- ERROR!
```

This does not mean that you cannot display a number in a label, however. If you put quotation marks around the number, it becomes a string. The following statement will work:

```
resultLabel.Text = "5";
```

## Clearing a Label

In code, if you want to clear the text that is displayed in a Label control, simply assign an empty string ("") to the control's Text property, as shown here:

```
answerLabel.Text = "";
```

In Tutorial 2-3, you will work with some of the Label control properties that we have discussed in this section.

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_106_0.png)

## Tutorial 2-3: Creating the Language Translator Application

In this tutorial, you will create an application that displays the phrase “Good Morning” in different languages. The form will have three buttons: one for Italian, one for Spanish, and one for German. When the user clicks any of these buttons, the translated phrase will appear in a Label control.

- Step 1: Start Visual Studio and begin a new Windows Forms Application project named Language Translator.

- Step 2: Set up the application's form as shown in Figure 2-59. Notice that the form's Text property is set to Language Translator. The form has two Label controls and three Button controls. The names of the controls are shown in the figure. As you place each of the controls on the form, refer to Table 2-3 for the relevant property settings.

## Figure 2-59 The Language Translator form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_106_1.png)

- Step 3: Once you have the form and its controls set up, you can create the Click event handlers for the Button controls. In the Designer, double-click the italianButton control. This will open the code editor, and you will see an empty event handler named italianButton_Click. Write the following statement inside the event handler:

```
translationLabel.Text = "Buongiorno";
```

## Table 2-3 Control property settings

| Control Name | Control Type | Property Settings |
| :--- | :--- | :--- |
| instructionLabel | Label | Text: Select a language and I will say Good Morning. |
| translationLabel | Label | AutoSize: False<br>BorderStyle: FixedSingle<br>Font: Microsoft Sans Serif (Style: Bold, Size: 10 point)<br>Text: (The contents of the Text property have been erased.)<br>TextAlign: MiddleCenter |
| italianButton | Button | Text: Italian |
| spanishButton | Button | Text: Spanish |
| germanButton | Button | Text: German |

- Step 4: Switch your view back to the Designer and double-click the spanishButton control. In the code editor you will see an empty event handler named spanishButton_Click. Write the following statement inside the event handler: `translationLabel.Text = "Buenos Dias";`

- Step 5: Switch your view back to the Designer and double-click the germanButton control. In the code editor you will see an empty event handler named germanButton_Click. Write the following statement inside the event handler: `translationLabel.Text = "Guten Morgen";`

- Step 6: The form's code should now appear as shown in Program 2-1. Note that the line numbers are not part of the code. The line numbers are shown so that you and your instructor can more easily refer to different parts of the program. The lines that appear in boldface are the ones that you typed. Make sure the code you typed appears exactly as shown here. (Don't forget the semicolons!)

## Program 2-1 Completed Form1 code for the Language Translator application

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace Language_Translator
12 {
13 public partial class Form1 : Form
14 {
15 public Form1()
16 {
17 InitializeComponent();
18 }
```
