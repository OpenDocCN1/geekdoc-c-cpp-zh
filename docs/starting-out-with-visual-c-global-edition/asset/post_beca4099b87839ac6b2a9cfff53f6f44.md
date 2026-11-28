
an argument and return the highest value in the array. This method uses an algorithm similar to the algorithm that you saw earlier in this chapter for finding the highest value in an array.

Step 5: Type the comments and code for the Lowest method, shown in lines 65–86 of Program 7-2. The purpose of the Lowest method is to accept an int array as an argument and return the lowest value in the array. This method uses an algorithm similar to the algorithm that you saw earlier in this chapter for finding the lowest value in an array.

Step 6: Now you create the Click event handlers for the Button controls. Switch back to the Designer and double-click the getScoresButton control. This opens the code editor, and you will see an empty event handler named getScoresButton_Click. Complete the getScoresButton_Click event handler by typing the code shown in lines 90–134 in Program 7-2. Let’s review this code:

Line 90: This is the beginning of a try-catch statement that handles any exceptions that are thrown while reading and processing data from the file. If an exception occurs in the try block (lines 92–128), the program jumps to the catch block, and line 133 displays an error message.

Lines 93–99: The following declarations appear in these lines:

- SIZE—a constant, set to 5, for the number of test scores
- scores—an int array that holds the test scores
- index—an int variable, initialized to 0, that is used in a loop to step through the elements of the scores array
- highestScore—an int that holds the highest score
- lowestScore—an int that holds the lowest score
- averageScore—a double that holds the average score
- inputFile—a variable that references the StreamReader object that is used to read data from the file

Line 102: After this statement executes, the TestScores.txt file will be opened for reading, and the inputFile variable will reference a StreamReader object that is associated with the file.

Line 105: This is the beginning of a while loop that iterates as long as the end of the TestScores.txt file has not been reached and as long as index is less than scores.Length. (Recall that index starts with the value 0.)

Line 107: This statement reads a line of text from the file and assigns it to the array element scores[index].

Line 108: This statement increments the index variable.

Line 112: This statement closes the TestScores.txt file.

Lines 115–118: This foreach loop displays the contents of the scores array in the testScoresListBox control.

Line 121: This statement calls the Highest method, passing the scores array as an argument. The method returns the highest value in the array, which is assigned to the highestScore variable.

Line 122: This statement calls the Lowest method, passing the scores array as an argument. The method returns the lowest value in the array, which is assigned to the lowestScore variable.

Line 123: This statement calls the Average method, passing the scores array as an argument. The method returns the average of the values in the array, which is assigned to the averageScore variable.

Lines 126–128: These statements display the highest score, lowest score, and average score.

Step 7: Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the exitButton_Click event handler by typing the code shown in lines 139–140 in Program 7-2.

Step 8: Save the project. Then, press on the keyboard or click the Start Debugging button on the toolbar to compile and run the application. When the application runs, click the Get Scores button. This should display a set of test scores in ListBox as well as the highest, lowest, and average of the test scores, as shown in Figure 7-28. Click the Exit button to exit the application.

## Figure 7-28 The Test Average application

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_452_0.png)

## Program 7-2 Completed code for Form1 in the Test Average application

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

namespace Test_Average
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        // The Average method accepts an int array argument
        // and returns the Average of the values in the array.
        private double Average(int[] iArray)
        {
            int total = 0; // Accumulator, initialized to 0
            double average; // To hold the average

            // Step through the array, adding each element to
            // the accumulator.

            for (int index = 0; index < iArray.Length; index++)
            {
                total += iArray[index];
            }

            // Calculate the average.
            average = (double) total / iArray.Length;

            // Return the average.
            return average;
        }

        // The Highest method accepts an int array argument
        // and returns the highest value in that array.
        private int Highest(int[] iArray)
        {
            // Declare a variable to hold the highest value, and
            // initialize it with the first value in the array.
            int highest = iArray[0];

            // Step through the rest of the array, beginning at
            // element 1. When a value greater than highest is found,
            // assign that value to highest.
            for (int index = 1; index < iArray.Length; index++)
            {
            if (iArray[index] > highest)
            {
                highest = iArray[index];
            }
            }

            // Return the highest value.
            return highest;
        }

        // The Lowest method accepts an int array argument
        // and returns the lowest value in that array.
        private int Lowest(int[] iArray)
        {
            // Declare a variable to hold the lowest value, and
            // initialize it with the first value in the array.
            int lowest = iArray[0];

            // Step through the rest of the array, beginning at
            // element 1. When a value less than lowest is found,
            // assign that value to lowest.
            for (int index = 1; index < iArray.Length; index++)
            {
            if (iArray[index] < lowest)
            {
                lowest = iArray[index];
            }
            }

            // Return the lowest value.
            return lowest;
        }

        private void getScoresButton_Click(object sender, EventArgs e)
        {
            try
            {
                // Local variables
                const int SIZE = 5; // Number of tests
                int[] scores = new int[SIZE]; // Array of test scores
                int index = 0; // Loop counter
                int highestScore; // To hold the highest score
                int lowestScore; // To hold the lowest score
                double averageScore; // To hold the average score
                StreamReader inputFile; // For file input

                // Open the file and get a StreamReader object.
                inputFile = File.OpenText("TestScores.txt");

                // Read the test scores into the array.
                while (!inputFile.EndOfStream && index < scores.Length)
                {
                    scores[index] = int.Parse(inputFile.ReadLine());
                    index++;
                }

                // Close the file.
                inputFile.Close();

                // Display the test scores.
                foreach (int value in scores)
                {
                    testScoresListBox.Items.Add(value);
                }

                // Get the highest, lowest, and average scores.
                highestScore = Highest(scores);
                lowestScore = Lowest(scores);
                averageScore = Average(scores);

                // Display the values.
                highScoreLabel.Text = highestScore.ToString();
                lowScoreLabel.Text = lowestScore.ToString();
                averageScoreLabel.Text = averageScore.ToString("n1");
            }
            catch (Exception ex)
            {
                // Display an error message.
                MessageBox.Show(ex.Message);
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

## 7.6 Advanced Algorithms for Sorting and Searching Arrays

**CONCEPT:** A sorting algorithm is used to arrange data into some order. A search algorithm is a method of locating a specific item in a larger collection of data. The selection sort and the binary search are popular sorting and searching algorithms.

### The Selection Sort Algorithm

Often the data in an array must be sorted in some order. Customer lists, for instance, are commonly sorted in alphabetical order. Student grades might be sorted from highest to lowest. Product codes could be sorted so all the products of the same color are stored together. In this section, we explore how to write your own sorting algorithm. A sorting algorithm is a technique for scanning through an array and rearranging its contents in some specific order. The algorithm that we explore is called the selection sort.

The selection sort works like this: The smallest value in the array is located and moved to element 0. Then the next smallest value is located and moved to element 1. This process continues until all the elements have been placed in their proper order. Let’s see how the selection sort works when arranging the elements of the array in Figure 7-29.

### Figure 7-29 Values in an array

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_455_0.png)

The selection sort scans the array, starting at element 0, and locates the element with the smallest value. Then, the contents of this element are swapped with the contents of element 0. In this example, the 1 stored in element 5 is swapped with the 5 stored in element 0. After the swap, the array appears as shown in Figure 7-30.

### Figure 7-30 Values in the array after the first swap

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_455_1.png)

Then, the algorithm repeats the process, but because element 0 already contains the smallest value in the array, it can be left out of the procedure. This time, the algorithm begins the scan at element 1. In this example, the value in element 2 is swapped with the value in element 1. Then, the array appears as shown in Figure 7-31.
