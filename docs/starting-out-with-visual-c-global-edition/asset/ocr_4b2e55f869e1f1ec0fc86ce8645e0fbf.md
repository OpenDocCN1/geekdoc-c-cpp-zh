```
11 // Declare a StreamReader variable.
12 StreamReader inputFile;
14 // Open the file and get a StreamReader object.
15 inputFile = File.OpenText("Values.txt");
18 // Read the file's contents into the array.
19 while (index < numbers.Length && inputFile.EndOfStream)
20 {
21 numbers[index] = int.Parse(inputFile.ReadLine());
22 index++;
24 // Close the file.
25 inputFile.Close();
28 // Display the array elements in the list box.
29 foreach (int value in numbers)
30 {
31 outputListBox.Items.Add(value);
33 catch (Exception ex)
35 // Display an error message.
37 MessageBox.Show(ex.Message);
39 }
```

The try-catch statement handles any file-related errors. Here is a summary of the code inside the try block:

+   - Lines 6 and 7 create an `int` array with five elements.
+   - Line 10 declares an `int` variable named `index`, initialized with the value 0. This variable will be used in a loop to hold subscript values.
+   - Line 13 declares a `StreamReader` variable named `inputFile`. (You do not see it in this code sample, but the directive using System.IO; appears at the top of the file. This is required for the `StreamReader` declaration in line 13.)
+   - Line 16 opens a file named Values.txt for reading. After this statement executes, the `inputFile` variable references a `StreamReader` object that is associated with the file.
+   - Line 19 is the beginning of a `while` loop that reads items from the file and assigns them to elements of the `numbers` array. Notice that the loop tests two Boolean expressions connected by the `&&` operator. The first expression is `index < numbers.Length`. The purpose of this expression is to prevent the loop from writing beyond the end of the array. When the array is full, the loop stops. The second expression is `!inputFile.EndOfStream`. The purpose of this expression is to prevent the loop from reading beyond the end of the file. When there are no more values to read from the file, the loop stops.
+   - Inside the loop, line 21 reads a line of text from the file, converts it to an `int`, and assigns the `int` to `numbers[index]`. Then, line 22 increments `index`.
+   - Line 26 closes the file.
+   - The `foreach` loop in lines 29–32 displays the array elements in the `outputListBox` control.

Figure 7-14 shows the application's form after the `Get Values` button has been clicked.