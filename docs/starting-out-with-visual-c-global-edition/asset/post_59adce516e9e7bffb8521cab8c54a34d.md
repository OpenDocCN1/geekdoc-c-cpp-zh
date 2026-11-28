

Figure 7-24 Flowchart for finding the highest value in an array

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_446_0.png)

In some programs, you are more interested in finding the lowest value than the highest value in a set of data. For example, suppose you are writing a program that stores several players' golf scores in an array and you need to find the best score. In golf, the lower the score the better, so you need an algorithm that finds the lowest value in the array.

The algorithm for finding the lowest value in an array is very similar to the algorithm for finding the highest score. It works like this: You create a variable to hold the lowest value (the following example names this variable lowest). Then, you assign the value at element 0 to the lowest variable. Next, you use a loop to step through the rest of the array elements, beginning at element 1. Each time the loop iterates, it compares an array element to the lowest variable. If the array element is less than the lowest variable, then the value in the array element is assigned to the lowest variable. When the loop finishes, the lowest variable contains the lowest value in the array. The flowchart in Figure 7-25 illustrates this logic.

Figure 7-25 Flowchart for finding the lowest value in an array

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_447_0.png)

The following code demonstrates this algorithm:

```
// Create an array.
int[] numbers = { 8, 1, 12, 6, 2 };
// Declare a variable to hold the lowest value, and
// initialize it with the first value in the array.
int lowest = numbers[0];
// Step through the rest of the array, beginning at
// element 1. When a value less than lowest is found,
// assign that value to lowest.
for (int index = 1; index < numbers.Length; index++)
{
    if (numbers[index] < lowest)
    {
        lowest = numbers[index];
    }
}
// Display the lowest value.
MessageBox.Show("The lowest value is " + lowest);
```

## Partially Filled Arrays

Sometimes you need to store a series of items in an array, but you do not know the number of items in the series. As a result, you do not know the exact number of elements needed for the array. One solution is to make the array large enough to hold the largest possible number of items. This can lead to another problem, however. If the actual number of items stored in the array is less than the number of elements, the array will be only partially filled. When you process a partially filled array, you must process only the elements that contain valid data items.

A partially filled array is normally used with an accompanying integer variable that holds the number of items that are actually stored in the array. If the array is empty, then 0 is stored in this variable because there are no items in the array. Each time an item is added to the array, the variable is incremented. When code steps through the array's elements, the value of this variable is used instead of the array's size to determine the maximum subscript.

For example, in the Chap07 folder of the Student Sample Programs, you will find a project named Partially Filled Array. When you click the Go button, the application reads up to 100 values from a file named Values.txt and stores them in a 100-element int array. If the file contains fewer than 100 values, the application will partially fill the array. The contents of the array are then displayed in a list box. Figure 7-26 shows the application's form just after the user has clicked the Go button. The following code shows the Click event handler for the Get Values button.

Figure 7-26 The Partially Filled Array application

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_448_0.png)

```
1 private void goButton_Click(object sender, EventArgs e)
2 {
3 try
4 {
5 // Create an array to hold items read from the file.
6 const int SIZE = 100;
7 int[] numbers = new int[SIZE];
8
9 // Variable to hold the number of items stored in
10 // the array
11 int count = 0;
12
13 // Declare a StreamReader variable.
14 StreamReader inputFile;
15
16 // Open the file and get a StreamReader object.
17 inputFile = File.OpenText("Values.txt");
18
19 // Read the file's contents into the array until the
// end of the file is reached, or the array is full.
while (!inputFile.EndOfStream && count < numbers.Length)
{
    // Read the next item from the file.
    numbers[count] = int.Parse(inputFile.ReadLine());
    // Increment count.
    count++;
}
// Close the file.
inputFile.Close();
// Display the array elements in the list box.
outputListBox.Items.Add("The file contains " + count +
    " items:");
for (int index = 0; index < count; index++)
{
    outputListBox.Items.Add(numbers[index]);
}
}
catch (Exception ex)
{
    // Display an error message.
    MessageBox.Show(ex.Message);
}
```

Let's examine the code in detail:

- Line 3 is the beginning of a try-catch statement that handles any errors that might result while reading data from the file.
- Line 6 declares a constant, SIZE, initialized with the value 100.
- Line 7 declares an int array named numbers using SIZE as the size declarator. As a result, the values array has 100 elements.
- Line 11 declares an int variable named count, which holds the number of items that are stored in the numbers array. Notice that count is initialized with 0 because there are no values stored in the array.
- Line 14 declares a StreamReader variable named inputFile. (You do not see it in this code sample, but the directive using System.IO; appears at the top of the file. This is required for the StreamReader declaration in line 14.)
- Line 17 opens a file named Values.txt for reading. After this statement executes, the inputFile variable references a StreamReader object that is associated with the file.
- Line 21 is the beginning of a while loop that reads items from the file and assigns them to elements of the numbers array. Notice that the loop tests two Boolean expressions connected by the && operator. The first expression is !inputFile.EndOfStream. The purpose of this expression is to prevent the loop from reading beyond the end of the file. When there are no more values to read from the file, the loop stops. The second expression is count < numbers.Length. The purpose of this expression is to prevent the loop from writing beyond the end of the array. When the array is full, the loop will stop.
- Inside the loop, line 24 reads a line of text from the file, converts it to an int, and assigns the int to numbers[index].
- Then, line 27 increments the count variable. Each time a number is assigned to an array element, the count variable is incremented. As a result, the count variable holds the number of items that are stored in the array.

- Line 31 closes the file.

- The `For` loop in lines 37–40 displays the array elements in the `outputListBox` control. Rather than stepping through all the elements in the array, however, the loop steps through only the elements that contain values. Notice that the loop iterates as long as `index` is less than `count`. Because `count` contains the number of items stored in the array, the loop stops when the element containing the last valid value has been displayed.

Now that you’ve seen several algorithms for processing the contents of an array, you should practice writing some of them yourself. Tutorial 7-2 takes you through the process of writing an application that reads data from a file into an `int` array and then determines the highest, lowest, and average values in the array.

## Tutorial 7-2: Processing an Array

In this tutorial, you complete an application that reads five test scores from a file and stores the test scores in an array. The application displays the test scores as well as the highest score, the lowest score, and the average score. Figure 7-27 shows the application’s form, which has already been created for you. A set of five test scores is stored in a file named TestScores.txt, which has also been created for you.

Figure 7-27 The Test Average application’s form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_450_0.png)

- **Step 1:** Start Visual Studio. Open the project named *Test Average* in the *Chap07* folder of the Student Sample Programs.

- **Step 2:** Open Form1 form’s code in the code editor. Insert the `using System.IO;` directive shown in line 10 of Program 7-2 at the end of this tutorial. This statement is necessary because we will be using the `StreamReader` class, and it is part of the `System.IO` namespace in the .NET Framework.

- **Step 3:** With the code editor still open, type the comments and code for the `Average` method, shown in lines 21–40 of Program 7-2. The purpose of the `Average` method is to accept an `int` array as an argument and return the average of the values in the array. This method uses an algorithm similar to the array averaging you saw earlier in this chapter.

- **Step 4:** Type the comments and code for the `Highest` method, shown in lines 42–63 of Program 7-2. The purpose of the `Highest` method is to accept an `int` array as
