This continues until the loop is finished. At that time, each element in the array is assigned a random number.

Lines 37–41: These statements display the array elements in the `firstLabel`, `secondLabel`, `thirdLabel`, `fourthLabel`, and `fifthLabel` controls.

**Step 3:** Switch your view back to the **Designer** and double-click the `exitButton` control. In the code editor you will see an empty event handler named `exitButton_Click`. Complete the `exitButton_Click` event handler by typing the code shown in lines 46–47 in Program 7-1.

**Step 4:** Save the project. Then, press **[key]** on the keyboard, or click the **Start Debugging** button **[icon]** on the toolbar to compile and run the application. When the application runs, click the **Generate Numbers** button. The application should display a set of random numbers in the Label controls. Click the **Generate Numbers** button several more times to see different sets of random numbers. When you are finished, click the **Exit** button to exit the application.

# Program 7-1 Completed code for Form1 in the Lottery Numbers application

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
11 namespace Lottery_Numbers
12 {
13     public partial class Form1 : Form
14     {
15         public Form1()
16         {
17             InitializeComponent();
18         }
19
20         private void generateButton_Click(object sender, EventArgs e)
21         {
22             // Create an array to hold the numbers.
23             const int SIZE = 5;
24             int[] lotteryNumbers = new int[SIZE];
25
26             // Create a Random object.
27             Random rand = new Random();
28
29             // Fill the array with random numbers, in the range
30             // of 0 through 99.
31             for (int index = 0; index < lotteryNumbers.Length; index++)
32             {
33                 lotteryNumbers[index] = rand.Next(100);
34             }
35
36             // Display the array elements in the Label controls.
37             firstLabel.Text = lotteryNumbers[0].ToString();
38             secondLabel.Text = lotteryNumbers[1].ToString();
```