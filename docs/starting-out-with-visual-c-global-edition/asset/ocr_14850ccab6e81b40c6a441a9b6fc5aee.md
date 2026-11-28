# Figure 8-6 Test averages displayed

![](bbox=[0.42, 0.125, 0.71, 0.3])

# Program 8-4 Completed code for Form1 in the CSV Reader application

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
using System.IO;

namespace CSV_Reader
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void getScoresButton_Click(object sender, EventArgs e)
        {
            try
            {
                StreamReader inputFile; // To read the file
                string line; // To hold a line from the file
                int count = 0; // Student counter
                int total; // Accumulator
                double average; // Test score average

                // Create a delimiter array.
                char[] delim = { ',', ' ' };

                // Open the CSV file.
                inputFile = File.OpenText("Grades.csv");

                while (!inputFile.EndOfStream)
                {
                    // Increment the student counter.
                    count++;

                    // Read a line from the file.
                    line = inputFile.ReadLine();
```