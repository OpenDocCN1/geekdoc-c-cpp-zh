
> NOTE: In this text, the values that are passed into a method are called arguments, and the variables that receive those values are called parameters. There are several variations of these terms in use. In some circles these terms are switched in meaning. Also, some call the arguments *actual parameters* and call the parameters *formal parameters*. Others use the terms *actual argument* and *formal argument*. Regardless of which set of terms you use, it is important to be consistent.

In Tutorial 6-2, you will complete an application that calls a method and passes an argument to it.

## Tutorial 6-2: Passing an Argument to a Method

VideoNote Tutorial 6-2: Passing an Argument to a Method

In this tutorial, you complete the Cards project in the Chap06 folder of this book's Student Sample Programs. The project's form, shown in Figure 6-12, has already been created for you. The PictureBox controls show the images of three cards. Each PictureBox control's Visible property is set to False, so they do not initially appear when the application runs. After you complete the application, the user can select a card's name from the ListBox, click the Show Card button, and the image of the selected card will appear.

## Figure 6-12 The Cards project's form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_374_0.png)

- Step 1: Start Visual Studio. Open the project named Cards in the Chap06 folder of this book's Student Sample Programs.

- Step 2: Program 6-4, at the end of this tutorial, shows the form's completed code. Open the code editor and type the comments and code for the ShowCard method, shown in lines 20–36 of Program 6-4.

The purpose of the ShowCard method is to display one of the card PictureBox controls. Let's take a closer look at the code.

Line 22: This is the beginning of the method. The method has a string parameter named card. When we call the method, we pass the item that the user selected in the ListBox as an argument, and the method displays the specified card.

Lines 24-35: This is a switch statement that tests the value of the card parameter. If card is equal to "Ace of Spades", the program jumps to the case statement in line 26 and calls the ShowAceSpades method in line 27. If card is equal to "10 of Hearts", the program jumps to the case statement in line 29 and calls the ShowTenHearts method in line 30. If card is equal to "King of Clubs", the program jumps to the case statement in line 32 and calls the ShowKingClubs method in line 33.

- **Step 3:** Type the comments and code for the ShowAceSpades method, shown in lines 38–45 of Program 6-4. This method makes the aceSpadesPictureBox control visible, and the other PictureBox controls invisible.

- **Step 4:** Type the comments and code for the ShowTenHearts method, shown in lines 47–54 of Program 6-4. This method makes the tenHeartsPictureBox control visible and the other PictureBox controls invisible.

- **Step 5:** Type the comments and code for the ShowKingClubs method, shown in lines 56–63 of Program 6-4. This method makes the kingClubsPictureBox control visible, and the other PictureBox controls invisible.

- **Step 6:** Next, you create the Click event handlers for the Button controls. Switch back to the Designer and double-click the showCardButton control. This opens the code editor, and you will see an empty event handler named showCardButton_Click. Complete the showCardButton_Click event handler by typing the code shown in lines 67–76 in Program 6-4.

Let's review this code. The if statement in line 68 determines whether the user has selected an item in the cardListBox. If a value has been selected, line 70 calls the ShowCard method. Notice that the item that was selected in the ListBox (converted to a string) is passed as an argument. If the user has not selected an item in the cardListBox control, the else clause in line 72 takes over, and lines 74–75 display a message box telling the user to select a card.

- **Step 7:** Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the exitButton_Click event handler by typing the code shown in lines 81–82 in Program 6-4.

- **Step 8:** Save the project. Then, press  on the keyboard or click the Start Debugging button  on the toolbar to compile and run the application. Test the application by selecting each card's name in the ListBox and clicking the Show Card button. When you are finished, click the Exit button to exit the application.

## Program 6-4 Completed code for Form1 in the Cards application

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

namespace Cards
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        // The ShowCard method accepts a string that names
        // the selected card, and displays that card.
        private void ShowCard(string card)
        {
            switch (card)
            {
                case "Ace of Spades" :
                    ShowAceSpades();
                    break;
                case "10 of Hearts":
                    ShowTenHearts();
                    break;
                case "King of Clubs":
                    ShowKingClubs();
                    break;
            }
        }

        // The ShowAceSpades method makes the Ace of Spades
        // visible and the other cards invisible.
        private void ShowAceSpades()
        {
            aceSpadesPictureBox.Visible = true;
            tenHeartsPictureBox.Visible = false;
            kingClubsPictureBox.Visible = false;
        }

        // The ShowTenHearts method makes the Ten of Hearts
        // visible and the other cards invisible.
        private void ShowTenHearts()
        {
            tenHeartsPictureBox.Visible = true;
            aceSpadesPictureBox.Visible = false;
            kingClubsPictureBox.Visible = false;
        }

        // The ShowKingClubs method makes the King of Clubs
        // visible and the other cards invisible.
        private void ShowKingClubs()
        {
            kingClubsPictureBox.Visible = true;
            aceSpadesPictureBox.Visible = false;
            tenHeartsPictureBox.Visible = false;
        }

        private void showCardButton_Click(object sender, EventArgs e)
        {
            // If a card is selected in the ListBox, display it.
            if (cardListBox.SelectedIndex != -1)
            {
                ShowCard(cardListBox.SelectedItem.ToString());
            }
            else
            {
                MessageBox.Show("Please select a card from " +
                "the list box.");
            }
        }

        private void exitButton_Click(object sender, EventArgs e)
        {
            // Close the form.
            this.Close();
        }
    }
}
```

## Argument and Parameter Data Type Compatibility

When you pass an argument to a method, the argument's data type must be assignment compatible with the receiving parameter's data type. Otherwise, an error occurs when you try to compile the code. We discussed assignment compatibility in Chapter 3. Here is a summary of how it applies to argument passing when using strings, ints, doubles, and decimals:

- You can pass only string arguments into string parameters.
- You can pass int arguments into int parameters, but you cannot pass double or decimal arguments into int parameters.
- You can pass either double or int arguments into double parameters, but you cannot pass decimal values into double parameters.
- You can pass either decimal or int arguments to decimal parameters, but you cannot pass double arguments into decimal parameters.

## Parameter Variable Scope

Recall from Chapter 3 that a variable's scope is the part of the program where the variable may be accessed. A variable is visible only to statements inside the variable's scope. A parameter variable's scope is the method in which the parameter is declared. No statement outside the method can access the parameter variable.

## Passing Multiple Arguments

Often it is useful to pass more than one argument to a method. The following code sample shows a method that accepts two arguments. The name of the method is ShowMax. It accepts two int arguments and displays the value of the argument that is greatest. If the arguments are equal, it displays a message saying so. (This method can be found in the Max project in the Chap06 folder of this book's Student Sample Programs.)

```
private void ShowMax(int num1, int num2)
{
    if (num1 == num2)
    {
        MessageBox.Show("The numbers are equal.");
    }
    else if (num1 > num2)
    {
```
