+   - Line 9 declares a `StreamWriter` variable named `outputFile`. (You do not see it in this code sample, but the directive using `System.IO;` appears at the top of the file. This is required for the `StreamWriter` declaration in line 9.)
+   - Line 12 creates a file named Values.txt for writing. After this statement executes, the `outputFile` variable will reference a `StreamWriter` object that is associated with the file.
+   - Line 15 is the beginning of a `for` loop. The loop iterates once for each element of the array. During the loop's iterations, the `index` variable will be assigned the values 1, 2, 3, 4 and 5.
+   - Inside the loop, line 17 writes the array element `numbers[index]` to the file.
+   - Line 21 closes the file.
+   - Line 24 displays a message box letting the user know the operation is done.

Figure 7-13 shows the contents of the Values.txt file, opened in Notepad, after the OK button has been clicked.

# Figure 7-13 Contents of the Values.txt file

![](bbox=[0.41, 0.37, 0.71, 0.56])

# Reading Values from a File and Storing Them in an Array

Reading the contents of a file into an array is also straightforward: Open the file and use a loop to read each item from the file, storing each item in an array element. The loop should iterate until either the array is filled or the end of the file is reached. For example, in the `Chap07` folder of the Student Sample Programs, you will find a project named `File To Array`. When you click the `Get Values` button, the application reads values from a file named Values.txt into an `int` array. The contents of the array are then displayed in a list box. The following code shows the Click event handler for the `Get Values` button.

```
1 private void getValuesButton_Click(object sender, EventArgs e)
2 {
3    try
4    {
5       // Create an array to hold items read from the file.
6       const int SIZE = 5;
7       int[] numbers = new int[SIZE];
8
9       // Counter variable to use in the loop
10      int index = 0;
```