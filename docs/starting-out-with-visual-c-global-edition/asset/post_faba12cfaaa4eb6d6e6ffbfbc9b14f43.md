
Line 3 creates an int array named myValues with three elements. The for loop that starts in line 6 uses an int variable named index as its counter. The index variable is initialized with the value 0 and is incremented after each loop iteration. The loop iterates as long as index is less than 3. So, the loop will iterate three times. As it iterates, the index variable is assigned the values 0, 1, and 2.

Inside the loop, the statement in line 8 assigns the value 99 to an array element, using the index variable as the subscript. This is what happens as the loop iterates:

- The first time the loop iterates, index is set to 0, so 99 is assigned to myValues[0].
- The second time the loop iterates, index is set to 1, so 99 is assigned to myValues[1].
- The third time the loop iterates, index is set to 2, so 99 is assigned to myValues[2].

## Invalid Subscripts

When working with an array, it is important that you do not use an invalid subscript. You cannot use a subscript that is less than 0 or greater than the size of the array minus 1. For example, suppose an array has 100 elements. The valid subscripts for the array are the integers 0 through 99. If you try to use any value outside this range, an exception will be thrown at runtime. The following code sample demonstrates how a loop that is not carefully written can cause such an exception to be thrown:

```
1 // Create an array to hold three integers.
2 const int SIZE = 3;
3 int[] myValues = new int[SIZE];
4
5 // Will this loop cause an exception?
6 for (int index = 0; index <= SIZE; index++)
7 {
8   myValues[index] = 99;
9 }
```

Notice that the for loop iterates as long as index is less than or equal to 3. During the loop's last iteration, index is set to 3, so the statement in line 8 attempts to make an assignment to myValues[3]. There is no element in the array with the subscript 3, so an exception will be thrown.

## The Length Property

In C#, all arrays have a Length property that is set to the number of elements in the array. For example, consider an array created by the following statement:

```
double[] temperatures = new double[25];
```

The temperatures array's Length property will be set to 25. If we executed the following statement, it would display the message “The temperatures array has 25 elements.”

```
MessageBox.Show("The temperatures array has " +
temperatures.Length + " elements.");
```

The Length property can be useful when processing the entire contents of an array with a loop. The subscript of the last element is always 1 less than the array's Length property. Here is an example:

```
for (int index = 0; index < temperatures.Length; index++)
{
  MessageBox.Show(temperatures[index].ToString());
}
```

NOTE: An array's Length property is read only, so you cannot change its value.

In Tutorial 7-1, you complete an application that generates a set of random numbers similar to those used in lotteries. The numbers will be stored in an array.

## Tutorial 7-1:
Using an Array to Hold a List of Random Lottery Numbers

### VideoNote
Tutorial 7-1:
Using an Array to Hold a List of Random Lottery Numbers

In this tutorial, you complete an application that randomly generates lottery numbers. The application form is shown in Figure 7-10. When the Generate Numbers button is clicked, the application will generate five two-digit integer numbers and store them in an array. The contents of the array will then be displayed in Label controls.

## Figure 7-10 The Lottery Numbers application's form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_425_0.png)

- 1. Start Visual Studio. Open the project named Lottery Numbers in the Chap07 folder of this book's Student Sample Programs.
- 2. Open the Form1 form in the Designer. Double-click the generateButton control. This will open the code editor, and you will see an empty event handler named generateButton_Click. Complete the generateButton_Click event handler by typing the code shown in lines 22–41 in Program 7-1. Let's take a closer look at the code:
- Line 23: This statement declares an int constant named SIZE, set to the value 5. This is used as an array size declarator.
- Line 24: This statement creates an int array named lotteryNumbers with five elements.
- Line 27: This statement creates a Random object, referenced by a variable named rand.
- Line 31: This for loop uses an int variable named index as its counter. The index variable is initialized with the value 0 and is incremented after each loop iteration. The loop iterates as long as index is less than lotteryNumbers.Length (which is 5). So, the loop will iterate five times. As it iterates, the index variable is assigned the values 0, 1, 2, 3, and 4.
- Line 33: This statement gets a random number in the range of 0 through 99 and assigns it to lotteryNumbers[index]. The first time the loop iterates, this statement assigns a random number to lotteryNumbers[0]. The second time this loop iterates, this statement assigns a random number to lotteryNumbers[1].

This continues until the loop is finished. At that time, each element in the array is assigned a random number.

Lines 37–41: These statements display the array elements in the `firstLabel`, `secondLabel`, `thirdLabel`, `fourthLabel`, and `fifthLabel` controls.

### Step 3: Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the exitButton_Click event handler by typing the code shown in lines 46–47 in Program 7-1.

### Step 4: Save the project. Then, press [key] on the keyboard, or click the Start Debugging button [icon] on the toolbar to compile and run the application. When the application runs, click the Generate Numbers button. The application should display a set of random numbers in the Label controls. Click the Generate Numbers button several more times to see different sets of random numbers. When you are finished, click the Exit button to exit the application.

## Program 7-1 Completed code for Form1 in the Lottery Numbers application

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
39             thirdLabel.Text = lotteryNumbers[2].ToString();
40             fourthLabel.Text = lotteryNumbers[3].ToString();
41             fifthLabel.Text = lotteryNumbers[4].ToString();
42     }
43
44     private void exitButton_Click(object sender, EventArgs e)
45     {
46         // Close the form.
47         this.Close();
48     }
49
50 }
```

## Watching for Off-by-One Errors

Because array subscripts start at 0 rather than 1, you have to be careful not to perform an off-by-one error. An off-by-one error occurs when a loop iterates one time too many or one time too few. For example, look at the following code sample:

```
1 // Create an array to hold three integers.
2 const int SIZE = 100;
3 int[] myValues = new int[SIZE];
4
5 // Assign 99 to each array element.
6 for (int index = 1; index < myValues.Length; index++)
7     {
8     myValues[index] = 99;
9     }
```

The intent of this code is to create an int array with 100 elements and assign the value 99 to each element; however, this code has an off-by-one error. During the loop's execution, the index variable is assigned the values 1 through 99 when it should be assigned the values 0 through 99. As a result, the first element, which is at subscript 0, is skipped.

## Using the foreach Loop with Arrays

C# provides a special loop that, in many circumstances, simplifies array processing. It is known as the foreach loop. When you use the foreach loop with an array, the loop automatically iterates once for each element in the array. For example, if you use the foreach loop with an eight-element array, the loop will iterate eight times. Because the foreach loop automatically knows the number of elements in an array, you do not have to use a counter variable to control its iterations, as with a regular for loop.

The foreach loop is designed to work with a temporary, read-only variable known as the iteration variable. Each time the foreach loop iterates, it copies an array element to the iteration variable. For example, the first time the loop iterates, the iteration variable will contain the value of element 0, the second time the loop iterates, the iteration variable will contain the value of element 1, and so forth.

Here is the general format of the foreach loop:

```
foreach(Type VariableName in ArrayName)
{
    statement;
    statement;
    etc.
}
```
