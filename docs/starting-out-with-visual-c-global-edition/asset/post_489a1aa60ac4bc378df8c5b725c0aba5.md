
Step 8: Next, you create the Click event handlers for the Button controls. Switch back to the Designer and double-click the getScoresButton control. This opens the code editor, and you will see an empty event handler named getScoresButton_Click. Complete the getScoresButton_Click event handler by typing the code shown in lines 122–145 in Program 7-5. Let's review this code:

Lines 122-124: These statements declare the following variables:

- averageScore—This variable is used to hold the average test score.
- numAboveAverage—This variable is used to hold the number of above-average test scores.
- numBelowAverage—This variable is used to hold the number of below-average test scores.

Line 127: This statement creates a List<int> object, referenced by the scoresList variable.

Line 130: This statement calls the ReadScores method, passing the scoresList object as an argument. After this statement executes, the scoresList object contains the test scores that are in the TestScores.txt file.

Line 133: This statement calls the DisplayScores method, passing the scoresList object as an argument. After this statement executes, the items in the scoresList object are displayed in the testScoresListBox control.

Line 136: This statement calls the Average method, passing the scoresList object as an argument. The method returns the average of the values in the scoresList object, which is assigned to the averageScore variable.

Line 137: This statement displays the average score in the averageLabel control.

Line 140: This statement calls the AboveAverage method, passing the scoresList object as an argument. The method returns the number of above-average scores in the scoresList object, which is assigned to the numAboveAverage variable.

Line 141: This statement displays the number of above-average scores in the aboveAverageLabel control.

Line 144: This statement calls the BelowAverage method, passing the scoresList object as an argument. The method returns the number of below-average scores in the scoresList object, which is assigned to the numBelowAverage variable.

Line 145: This statement displays the number of below-average scores in the belowAverageLabel control.

Step 9: Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the event handler by typing the code shown in lines 150–151 in Program 7-5.

Step 10: Save the project. Then, press on the keyboard or click the Start Debugging button () on the toolbar to compile and run the application. When the application runs, click the Get Scores button. This should display a set of test scores in the ListBox, as well as the average score, the number of above-average scores, and the number of below-average scores, as shown in Figure 7-43. Click the Exit button to exit the application.

### Figure 7-43 The Test Score List application

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_480_0.png)

### Program 7-5 Completed code for Form1 in the Test Scores List application

```csharp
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

namespace Test_Score_List
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        // The ReadScores method reads the scores from the
        // TestScores.txt file into the scoresList parameter.
        private void ReadScores(List<int> scoresList)
        {
            try
            {
                // Open the TestScores.txt file.
                StreamReader inputFile = File.OpenText("TestScores.txt");

                // Read the scores into the list.
                while (!inputFile.EndOfStream)
                {
                    scoresList.Add(int.Parse(inputFile.ReadLine()));
                }

                // Close the file.
                inputFile.Close();
            }
            catch (Exception ex)
            {
                // Display an error message.
                MessageBox.Show(ex.Message);
            }
        }

        // The DisplayScores method displays the contents of the
        // scoresList parameter in the ListBox control.
        private void DisplayScores(List<int> scoresList)
        {
            foreach (int score in scoresList)
            {
                testScoresListBox.Items.Add(score);
            }
        }

        // The Average method returns the average of the values
        // in the scoresList parameter.
        private double Average(List<int> scoresList)
        {
            int total = 0;       // Accumulator
            double average;      // To hold the average

            // Calculate the total of the scores.
            foreach (int score in scoresList)
            {
                total += score;
            }

            // Calculate the average of the scores.
            average = (double)total / scoresList.Count;

            // Return the average.
            return average;
        }

        // The AboveAverage method returns the number of
        // above average scores in scoresList.
        private int AboveAverage(List<int> scoresList)
        {
            int numAbove = 0;    // Accumulator

            // Get the average score.
            double avg = Average(scoresList);

            // Count the number of above average scores.
            foreach (int score in scoresList)
            {
                if (score > avg)
                {
                    numAbove++;
                }
            }

            // Return the number of above average scores.
            return numAbove;
        }

        // The BelowAverage method returns the number of
        // below average scores in scoresList.
        private int BelowAverage(List<int> scoresList)
        {
            int numBelow = 0; // Accumulator

            // Get the average score.
            double avg = Average(scoresList);

            // Count the number of below average scores.
            foreach (int score in scoresList)
            {
                if (score < avg)
                {
                    numBelow++;
                }
            }

            // Return the number of below average scores.
            return numBelow;
        }

        private void getScoresButton_Click(object sender, EventArgs e)
        {
            double averageScore; // To hold the average score
            int numAboveAverage; // Number of above average scores
            int numBelowAverage; // Number of below average scores

            // Create a List to hold the scores.
            List<int> scoresList = new List<int>();

            // Read the scores from the file into the List.
            ReadScores(scoresList);

            // Display the scores.
            DisplayScores(scoresList);

            // Display the average score.
            averageScore = Average(scoresList);
            averageLabel.Text = averageScore.ToString("n1");

            // Display the number of above average scores.
            numAboveAverage = AboveAverage(scoresList);
            aboveAverageLabel.Text = numAboveAverage.ToString();

            // Display the number of below average scores.
            numBelowAverage = BelowAverage(scoresList);
            belowAverageLabel.Text = numBelowAverage.ToString();
        }

        private void exitButton_Click(object sender, EventArgs e)
        {
            // Close the form.
            this.Close();
        }
    }
}
```

## Checkpoint

7.22 Write a statement that initializes a List with 4 values of the double data type.

7.23 Write a statement that adds a new value to the List object created in Checkpoint 7.22.

7.24 Write a statement that clears the contents of the List object created in Checkpoint 7.22.

7.25 Is it possible to write code that performs a sequential search, binary search, selection sort, and so forth, on a List? Why or why not?

## Key Terms

- Add method
- array
- binary search
- Clear method
- Count property
- elements
- foreach loop
- garbage collection
- IndexOf method
- initialization list
- Insert method
- iteration variable
- jagged array
- Length property
- List
- new operator
- off-by-one error
- one-dimensional
- rectangular arrays
- reference
- reference copy
- reference types
- reference variable
- Remove method
- RemoveAt method
- search algorithms
- selection sort
- sequential search algorithm
- size declarator
- subscript
- two-dimensional
- value types

## Review Questions

### Multiple Choice

1. ________ is a value type.
a. class type
b. array type
c. list type
d. bool type

2. ________ is a reference type.
a. int
b. double
c. String
d. bool

3. When you want to work with an object, you use a variable that holds a special value known as a(n) ________ to link the variable to the object.
a. union
b. reference
c. object linker
d. data coupling

4. The ________ creates an object in memory and returns a reference to that object.
a. = operator
b. object allocator
c. reference variable
d. new operator

5. A(n) ________ is an object that can hold a group of values that are all of the same data type.
a. array
b. collection
