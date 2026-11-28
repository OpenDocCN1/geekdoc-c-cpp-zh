conversion is successful, line 37 calls the CupsToOunces method, passing cups as an argument. The value that is returned from the method is assigned to the ounces variable, and in line 40 the value of the ounces variable is displayed in the ouncesLabel control. If the conversion is not successful, line 45 displays an error message.

+   Step 5: Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the exitButton_Click event handler by typing the code shown in lines 51–52 in Program 6-8.

+   Step 6: Save the project. Then, press [F5] on the keyboard, or click the Start Debugging button on the toolbar to compile and run the application. When the application runs, enter the value 1 into the cupsTextBox control and click the Convert button. The application should display 8.0 as the number of fluid ounces. Continue to test the application with other values. When you are finished, click the Exit button to exit the application.

# Program 6-8 Completed code for Form1 in the Cups To Ounces application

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

namespace Cups_To_Ounces
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        // The CupsToOunces method accepts a number
        // of cups as an argument and returns the
        // equivalent number of fluid ounces.
        private double CupsToOunces(double cups)
        {
            return cups * 8.0;
        }

        private void convertButton_Click(object sender, EventArgs e)
        {
            // Variables to hold cups and ounces
            double cups, ounces;

            // Get the number of cups.
            if (double.TryParse(cupsTextBox.Text, out cups))
            {
                // Convert the cups to ounces.
```