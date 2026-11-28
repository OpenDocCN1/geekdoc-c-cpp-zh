
## Tutorial 5-1: Using a Loop to Calculate an Account Balance

In this tutorial, you complete the *Ending Balance* application. The project has already been started for you and is located in the *Chap05* folder of this book’s Student Sample Programs. The application’s form is shown in Figure 5-7.

**VideoNote**
**Tutorial 5-1:**
Using a Loop
to Calculate
an Account Balance

### Figure 5-7 The Ending Balance form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_295_0.png)

When you complete the application, it will allow the user to enter an account’s starting balance into the `startingBalTextBox` control and the number of months that the account will be left to earn interest into the `monthsTextBox` control. When the user clicks the `calculateButton` control, the application calculates the account’s balance at the end of the time period. The account’s monthly interest rate is 0.005, and the interest is compounded monthly.

- **Step 1:** Start Visual Studio. Open the project named *Ending Balance* in the *Chap05* folder of this book’s Student Sample Programs.

- **Step 2:** Open the Form1 form in the **Designer**. The form is shown, along with the names of the important controls, in Figure 5-7.

- **Step 3:** Now you will create the Click event handlers for the Button controls. At the end of this tutorial, Program 5-1 shows the completed code for the form. You will be instructed to refer to Program 5-1 as you write the event handlers.

- In the **Designer**, double-click the `calculateButton` control. This opens the code editor, and you will see an empty event handler named `calculateButton_Click`. Complete the `calculateButton_Click` event handler by typing the code shown in lines 22–59 in Program 5-1. Let’s take a closer look at the code:

- **Line 23:** This statement declares a constant decimal named `INTEREST_RATE`, set to the value 0.005. This is the monthly interest rate.

- **Lines 26–28:** These statements declare the following variables:
  * `balance`, a decimal variable to hold the account balance.
  * `months`, an `int` variable to hold the number of months that the account will be left to earn interest.
  * `count`, an `int` that is used to count the months as a loop iterates. Notice that the `count` variable is initialized with the value 1.

Line 31: This `if` statement tries to convert `startingBalTextBox.Text` to a `decimal`. If the conversion is successful, the result is stored in the `balance` variable, and the program continues executing at line 33. If the conversion is not successful, the program jumps to the `else` clause in line 55, and line 58 displays the error message `Invalid value for starting balance`.

Line 34: This `if` statement tries to convert `monthsTextBox.Text` to an `int`. If the conversion is successful, the result is stored in the `months` variable, and the program continues executing at line 36. If the conversion is not successful, the program jumps to the `else` clause in line 49, and line 52 displays the error message `Invalid value for months`.

Line 37: This is the beginning of a `while` loop. The loop executes as long as the expression `count <= months` is true.

Lines 39-43: These statements are the body of the loop. Line 40 calculates the monthly interest and adds it to the `balance` variable. Line 43 adds 1 to the `count` variable.

Line 47: This statement executes after the loop has finished all of its iterations. It converts the value of the `balance` variable to a string (formatted as currency) and assigns the resulting string to the `endingBalanceLabel` control's `Text` property.

- **Step 4:** Switch your view back to the **Designer** and double-click the `clearButton` control. In the code editor you will see an empty event handler named `clearButton_Click`. Complete the `clearButton_Click` event handler by typing the code shown in lines 64–70 in Program 5-1.

- **Step 5:** Switch your view back to the **Designer** and double-click the `exitButton` control. In the code editor you will see an empty event handler named `exitButton_Click`. Complete the `exitButton_Click` event handler by typing the code shown in lines 75–76 in Program 5-1.

- **Step 6:** Save the project. Then, press `Ctrl+F5` on the keyboard, or click the **Start Debugging** button (▶) on the toolbar to compile and run the application.
First, enter 1000 as the starting balance and 48 as the number of months. Click the **Calculate Average** button and $1,270.49 should appear as the ending balance. Think about the value that you entered for the number of months. How many times did the `while` loop in line 36 iterate? (Answer: 48 times.)
Next, click the **Clear** button to clear the TextBoxes and the ending balance. Now, enter 100 as the starting balance and 1 as the number of months. Click the **Calculate Average** button and $100.50 should appear as the ending balance. How many times did the `while` loop iterate this time? (Answer: 1 time.)
Continue to test the application as you wish. When you are finished, click the **Exit** button and the form should close. (If you plan to continue to the next tutorial, leave this project open in Visual Studio.)

### Program 5-1 Completed Form1 code for the Ending Balance application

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

namespace Ending_Balance
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void calculateButton_Click(object sender, EventArgs e)
        {
            // Constant for the monthly interest rate.
            const decimal INTEREST_RATE = 0.005m;

            // Local variables
            decimal balance; // The account balance
            int months; // The number of months
            int count = 1; // Loop counter, initialized with 1

            // Get the starting balance.
            if (decimal.TryParse(startingBalanceTextBox.Text, out balance))
            {
                // Get the number of months.
                if (int.TryParse(monthsTextBox.Text, out months))
                {
                    // The following loop calculates the ending balance.
                    while (count <= months)
                    {
                        // Add this month's interest to the balance.
                        balance = balance + (INTEREST_RATE * balance);

                        // Add one to the loop counter.
                        count = count + 1;
                    }

                    // Display the ending balance.
                    endingBalanceLabel.Text = balance.ToString("c");
                }
                else
                {
                    // Invalid number of months was entered.
                    MessageBox.Show("Invalid value for months.");
                }
            }
            else
            {
                // Invalid starting balance was entered.
                MessageBox.Show("Invalid value for starting balance.");
            }
        }

        private void clearButton_Click(object sender, EventArgs e)
        {
            // Clear the TextBoxes and the endingBalanceLabel control.
            startingBalTextBox.Text = "";
            monthsTextBox.Text = "";
            endingBalanceLabel.Text = "";
            // Reset the focus.
            startingBalTextBox.Focus();
        }
        private void exitButton_Click(object sender, EventArgs e)
        {
            // Close the form.
            this.Close();
        }
    }
}
```

## Tutorial 5-2: Enhancing the Ending Balance Application

VideoNote
Tutorial 5-2:
Enhancing the
Ending
Balance
Application

In this tutorial, you enhance the Ending Balance application that you created in Tutorial 5-1. First, add a ListBox control to the application's form, as shown in Figure 5-8. Then modify the calculateButton_Click event handler so it displays each month's ending balance in the ListBox. Figure 5-9 shows an example of how the form will appear at run time, when the user has entered 1000 for the starting balance and 8 for the months.

### Figure 5-8 The modified Ending Balance form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_298_0.png)

- Step 1: Start Visual Studio and open the Ending Balance project that you completed in Tutorial 5-1.
- Step 2: Enlarge the form so it is roughly the size shown in Figure 5-8. (310 pixels wide by 325 pixels high should be sufficient.)
- Step 3: Create a ListBox control named detailListBox. Resize the ListBox as shown in Figure 5-8.
