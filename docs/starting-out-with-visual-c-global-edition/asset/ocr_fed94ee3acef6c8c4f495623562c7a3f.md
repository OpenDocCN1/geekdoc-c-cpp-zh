# Program 6-7 Code for the Sum application's Form1 form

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
11 namespace Sum
12 {
13     public partial class Form1 : Form
14     {
15         public Form1()
16         {
17             InitializeComponent();
18         }
19
20         // The Sum method accepts two int arguments
21         // and returns the sum of the arguments.
22         private int Sum(int num1, int num2)
23         {
24             return num1 + num2;
25         }
26
27         private void calculateButton_Click(object sender, EventArgs e)
28         {
29             // Declare variables to hold two ages and their sum.
30             int userAge, friendAge, combinedAge;
31
32             // Get the user's age.
33             if (int.TryParse(age1TextBox.Text, out userAge))
34             {
35             // Get the best friend's age.
36             if (int.TryParse(age2TextBox.Text, out friendAge))
37             {
38             // Get the sum of the ages.
39             combinedAge = Sum(userAge, friendAge);
40
41             // Display the combined age.
42             combinedAgeLabel.Text = combinedAge.ToString();
43             }
44             else
45             {
46             // Display an error message.
47             MessageBox.Show("Enter an integer for your age.");
48             }
49
50             else
51             {
52             // Display an error message.
53             MessageBox.Show("Enter an integer for your age.");
54             }
55         }
56
57         private void exitButton_Click(object sender, EventArgs e)
58         {
59             // Close the form.
```