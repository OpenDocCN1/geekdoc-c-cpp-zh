# Program 6-9 Completed code for Form1 in the Pay and Bonus application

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
11 namespace Pay_and_Bonus
12 {
13     public partial class Form1 : Form
14     {
15         // Constant field for the contribution rate
16         private const decimal CONTRIB_RATE = 0.05m;
17
18         public Form1()
19         {
20             InitializeComponent();
21         }
22
23         // The InputsIsValid method converts the user input and stores
24         // it in the arguments (passed by reference). If the conversion
25         // is successful, the method returns true. Otherwise it returns
26         // false.
27         private bool InputsIsValid(ref decimal pay, ref decimal bonus)
28         {
29             // Flag variable to indicate whether the input is good
30             bool inputGood = false;
31
32             // Try to convert both inputs to decimal.
33             if (decimal.TryParse(grossPayTextBox.Text, out pay))
34             {
35                 if (decimal.TryParse(bonusTextBox.Text, out bonus))
36                 {
37                     // Both inputs are good.
38                     inputGood = true;
39                 }
40                 else
41                 {
42                     // Display an error message for the bonus.
43                     MessageBox.Show("Bonus amount is invalid.");
44                 }
45             }
46             else
47             {
48                 // Display an error message for gross pay.
49                 MessageBox.Show("Gross pay is invalid.");
50             }
51
52             // Return the result.
53             return inputGood;
54         }
55
56         private void calculateButton_Click(object sender, EventArgs e)
57         {
```