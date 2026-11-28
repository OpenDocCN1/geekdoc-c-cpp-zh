CheckedChanged. Complete the yellowRadioButton_CheckedChanged event handler by typing the code shown in lines 22–25 in Program 4-5. The event handler is easy to understand. The if statement in line 22 determines whether the yellowRadioButton control is checked. If so, line 24 sets the form's background to yellow.

+   Step 4: Switch your view back to the Designer and double-click the redRadioButton control. This opens the code editor, and you see an empty event handler named redRadioButton_CheckedChanged. Complete the redRadioButton_CheckedChanged event handler by typing the code shown in lines 30–33 in Program 4-5.

+   Step 5: Switch your view back to the Designer and double-click the whiteRadioButton control. This opens the code editor, and you see an empty event handler named whiteRadioButton_CheckedChanged. Complete the whiteRadioButton_CheckedChanged event handler by typing the code shown in lines 38–41 in Program 4-5.

+   Step 6: Switch your view back to the Designer and double-click the normalRadioButton control. This opens the code editor, and you see an empty event handler named normalRadioButton_CheckedChanged. Complete the normalRadioButton_CheckedChanged event handler by typing the code shown in lines 46–49 in Program 4-5.

+   Step 7: Switch your view back to the Designer and double-click the exitButton control. In the code editor you see an empty event handler named exitButton_Click. Complete the exitButton_Click event handler by typing the code shown in lines 54–55 in Program 4-5.

+   Step 8: Save the program and run the application. Notice that the Back to Normal radio button is initially selected. That's because you set its Checked property to True in the Properties window. Click the other Radio buttons and notice that the form's background color changes immediately. When you are finished testing the application, click the Exit button to close it.

# Program 4-5 Completed Form1 code for the Color Theme application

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
11 namespace Color_Theme
12 {
13     public partial class Form1 : Form
14     {
15         public Form1()
16         {
17             InitializeComponent();
18         }
19
20         private void yellowRadioButton_CheckedChanged(object sender, EventArgs e)
21         {
```