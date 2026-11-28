Lines 30-36: This statement creates a two-dimensional decimal array named prices, initialized with the seat prices previously shown.
Line 39: This if statement converts the value entered into the rowTextBox control to an int and stores the result in the row variable. If the conversion is successful, the program continues. If the conversion fails, the program jumps to the else clause in line 74, and then line 77 displays an error message.
Line 42: This if statement converts the value entered into the colTextBox control to an int and stores the result in the col variable. If the conversion is successful, the program continues. If the conversion fails, the program jumps to the else clause in line 68, and then line 71 displays an error message.
Line 45: This if statement determines whether row is in the range of 0 through Max_Row. If so, the program continues. Otherwise, the program jumps to the else clause in line 61, and then lines 64–65 display an error message.
Line 48: This if statement determines whether col is in the range of 0 through Max_Col. If so, the program continues. Otherwise, the program jumps to the else clause in line 54, and then lines 57–58 display an error message.
Lines 51–52: This statement uses rows and col as subscripts to retrieve the selected seat's price from the prices array and then displays that value in the priceLabel control.

Step 3: Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the event handler by typing the code shown in lines 83–84 in Program 7-4.

Step 4: Save the project. Then, press the key on the keyboard or click the Start Debugging button on the toolbar to compile and run the application. When the application runs, experiment by entering row and column numbers for different seats and comparing the displayed price with the table previously shown. When you are finished, click the Exit button to end the application.

# Program 7-4 Completed code for Form1 in the Seating Chart application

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
11 namespace Seating_Chart
12 {
13 public partial class Form1 : Form
14 {
15 public Form1()
16 {
17 InitializeComponent();
18 }
19
20 private void displayPriceButton_Click(object sender, EventArgs e)
21 {
22 // Variables for the selected row and column
```