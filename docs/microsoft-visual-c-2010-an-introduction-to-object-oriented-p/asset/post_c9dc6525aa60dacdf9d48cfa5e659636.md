
application starts, and the right side shows the Form after the user has clicked the Yes button three times. Figure 5-21 shows the significant Form class code.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_239_0.png)

Figure 5-20 The BankBalance Form when it starts and after the user has clicked Yes three times

```
namespace LoopingBankBalGUI
{
    public partial class Form1 : Form
    {
        double bankBal = 1000;
        const double INT_RATE = 0.04;
        private void yesButton_Click(object sender, EventArgs e)
        {
            outputLabel.Text += String.Format("Bank balance is {0}\n",
                bankBal.ToString("C"));
            bankBal = bankBal + bankBal * INT_RATE;
        }

        private void noButton_Click(object sender, EventArgs e)
        {
            outputLabel.Text = "Have a nice day!";
        }
    }
}
```

Figure 5-21 Code for the LoopingBankBalGUI program

In the LoopingBankBalGUI program, you might also choose to disable the Yes button or make it invisible so that the user cannot select it again after clicking No.

No loop is written in the code in Figure 5-21 because a loop body execution is caused automatically each time a user clicks the Yes button on the Form. Whenever yesButton_Click() executes, the Text of the outputLabel is appended to include a new line that displays the bank balance, and then the bank balance is increased by the interest rate. It is important that the bankBal variable is initialized outside the yesButton_Click() method; if it was initialized within the method, the balance would be reset to the original value of $1000 with each new button click. In the application in Figure 5-21, the balances in the outputLabel are replaced with “Have a nice day!” when the user indicates no more balances are needed.

## You Do It

### Using a while Loop

In the next steps, you will write a program that continuously prompts the user for a valid ID number until the user enters one. For this application, assume that a valid ID number must be between 1000 and 9999 inclusive.

To create an application that verifies an ID number:

- 1. Open a new file in your text editor and enter the beginning of the program. It begins by declaring variables for an ID number, the user's input, and constant values for the highest and lowest acceptable ID numbers.

```
using System;
public class ValidID
{
    public static void Main()
    {
        int idNum;
        string input;
        const int LOW = 1000;
        const int HIGH = 9999;
```

- 2. Add code to prompt the user for an ID number and to then convert it to an integer.

```
Console.Write("Enter an ID number: ");
input = Console.ReadLine();
idNum = Convert.ToInt32(input);
```

- 3. Create a loop that continues while the entered ID number is out of range. While the number is invalid, explain valid ID parameters and reprompt the user, converting the input to an integer.

```
while(idNum < LOW || idNum > HIGH)
{
    Console.WriteLine("{0} is an invalid ID number",
    idNum);
    Console.Write("ID numbers must be ");
    Console.WriteLine("between {0} and {1} inclusive",
    LOW, HIGH);
    Console.Write("Enter an ID number: ");
    input = Console.ReadLine();
    idNum = Convert.ToInt32(input);
}
```

- 4. When the user eventually enters a valid ID number, the loop ends. Display a message and add closing curly braces for the Main() method and for the class.

```
Console.WriteLine("ID number {0} is valid", idNum);
```

- 5. Save the file as ValidID.cs. Compile and execute the program. A typical execution during which the user makes several invalid entries is shown in Figure 5-22.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_241_0.png)

Figure 5-22 Typical execution of ValidID program

### Using for Loops

In the next steps, you will write a program that creates a tipping table. Restaurant patrons can use this table to approximate the correct tip for meal prices from $10 to $100, at tipping percentage rates from 10% to 25%. The program uses several loops.

### To create the tipping table:

- 1. Open a new file in your text editor and enter the beginning of the program. It begins by declaring variables to use for the price of a dinner, a tip percentage rate, and the amount of the tip.

```
using System;
public class TippingTable
{
    public static void Main()
    {
        double dinnerPrice = 10.00;
        double tipRate;
        double tip;
    }
}
```

- 2. Next, create some constants. Every tip from 10% through 25% will be computed in 5% intervals, so declare those values as LOWRATE, MAXRATE, and TIPSTEP. Tips will be calculated on dinner prices up to $100.00 in $10.00 intervals, so declare those constants too.

```
const double LOWRATE = 0.10;
const double MAXRATE = 0.25;
const double TIPSTEP = 0.05;
const double MAXDINNER = 100.00;
const double DINNERSTEP = 10.00;
```

- 3. To create a heading for the table, display "Price". (For alignment, insert three spaces after the quotes and before the P in Price.) On the same line, use a loop that displays every tip rate from LOWRATE through MAXRATE in increments of TIPSTEP. In other words, the tip rates are 0.10, 0.15, 0.20, and 0.25. Complete the heading for the table using a WriteLine() statement that advances the cursor to the next line of output and a WriteLine() statement that displays a dashed line.

```
Console.Write(" Price");
for(tipRate = LOWRATE; tipRate <= MAXRATE;
    tipRate += TIPSTEP)
    Console.Write("{0, 8}", tipRate.ToString("F"));
Console.WriteLine();
Console.WriteLine(
    "-----------------------------------------------");
```

Recall that within a for loop, the expression before the first semicolon executes once, the middle expression is tested, the loop body executes, and then the expression to the right of the second semicolon executes. In other words, TIPSTEP is not added to tipRate until after the tipRate displays on each cycle through the loop.

As an alternative to typing 40 dashes in the WriteLine() statement, you could use the following loop to display a single dash 40 times. When the 40 dashes were completed, you could use WriteLine() to advance the cursor to a new line.

```
const int NUM_DASHES = 40;
for(int x = 0; x < NUM_DASHES; ++x)
    Console.Write("-");
Console.WriteLine();
```

- 4. Reset tipRate to 0.10. You must reset the rate because after the last loop, the rate will have been increased to greater than 0.25.

```
tipRate = LOWRATE;
```

- 5. Create a nested loop that continues while the dinnerPrice remains 100.00 (MAXDINNER) or less. Each iteration of this loop displays one row of the tip table. Within this loop, display the dinnerPrice, then loop to display four tips while the tipRate varies from 0.10 through 0.25. At the end of the loop, increase the dinnerPrice by 10.00, reset the tipRate to 0.10 so it is ready for the next row, and write a new line to advance the cursor.

```
while(dinnerPrice <= MAXDINNER)
{
    Console.Write("{0, 8}", dinnerPrice.ToString("C"));
    while(tipRate <= MAXRATE)
    {
        tip = dinnerPrice * tipRate;
        Console.Write("{0, 8}", tip.ToString("F"));
        tipRate += 0.05;
    }
    dinnerPrice += DINNERSTEP;
    tipRate = LOWRATE;
    Console.WriteLine();
}
```

Recall that the {0, 8} format string in the Write() statements displays the first argument in fields that are eight characters wide. You learned about format strings in Chapter 2.

- 6. Add two closing curly braces—one for the Main() method and one for the class.

- 7. Save the file as TippingTable.cs. Compile and execute the program. The output looks like Figure 5-23.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_244_0.png)

Figure 5-23 Output of TippingTable program

In the exercises at the end of this chapter, you will be instructed to make an interactive version of the TippingTable program in which many of the values are input by the user instead of being coded into the program.

## Chapter Summary

- • You can use a while loop to execute a body of statements continuously while a condition continues to be true. A while loop consists of the keyword while, followed by a Boolean expression within parentheses, followed by the body of the loop, which can be a single statement or a block of statements surrounded by curly braces.

- • When you use a for statement, you can indicate the starting value for the loop control variable, the test condition that controls loop entry, and the expression that alters the loop control variable, all in one convenient place. You begin a for statement with the keyword for, followed by a set of parentheses. Within the parentheses are three sections that are separated by exactly two semicolons. The three sections are typically used to initialize, test, and update the loop control variable.

- • The do loop checks the loop-controlling Boolean expression at the bottom of the loop after one repetition has occurred.

- • You can nest any combination of loops to achieve desired results.

- • In computer programs, totals frequently are accumulated—that is, summed one at a time in a loop.
