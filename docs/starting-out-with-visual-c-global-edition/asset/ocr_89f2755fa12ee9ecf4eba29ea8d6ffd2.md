The following code shows the Click event handler for the Go button, and a method named SetToZero:

```
1 // Click event handler for the goButton control.
2 private void goButton_Click(object sender, EventArgs e)
3 {
4     // Create an int array.
5     int[] numbers = { 1, 2, 3 };
6
7     // Display the array in the list box.
8     outputListBox.Items.Add("The array's original contents:");
9     foreach (int number in numbers)
10    {
11        outputListBox.Items.Add(number);
12    }
13
14    // Pass the array to the SetToZero method.
15    SetToZero(numbers);
16
17    // Display the array in the list box again.
18    outputListBox.Items.Add("");
19    outputListBox.Items.Add("After calling SetToZero:");
20    foreach (int number in numbers)
21    {
22        outputListBox.Items.Add(number);
23    }
24 }
25
26 // The SetToZero method accepts an int array as an
27 // argument and sets its elements to 0.
28 private void SetToZero(int[] iArray)
29 {
30    for (int index = 0; index < iArray.Length; index++)
31    {
32        iArray[index] = 0;
33    }
34 }
```

Let's take a closer look at the goButton_Click event handler:

+   - Line 5 creates an int array named numbers, initialized with the values 1, 2, and 3. Line 8 displays the string "The array's original contents:" in the outputListBox control.
+   - The foreach loop in lines 9–12 displays the contents of the numbers array in the outputListBox control. Look at Figure 7-17 and notice that the arrays values are 1, 2, and 3.
+   - Line 15 calls the SetToZero method, passing the numbers array as an argument.
+   - Line 18 displays a blank line in the outputListBox control, and line 19 displays the string "After calling SetToZero:".
+   - The foreach loop in lines 9–12 displays the contents of the numbers array in the outputListBox control. Look at Figure 7-17 and notice that the array's values are now 0, 0, and 0.

As you can see from Figure 7-17, the SetToZero method changed the values stored in the numbers array. Let's look at the SetToZero method:

+   - Notice in line 28 that the method accepts an int array as an argument. The parameter variable's name is iArray.