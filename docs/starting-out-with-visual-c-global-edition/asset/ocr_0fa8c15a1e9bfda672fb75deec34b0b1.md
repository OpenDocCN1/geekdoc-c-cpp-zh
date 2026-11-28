# Figure 5-13 The Squares application

![](bbox=[0.25, 0.11, 0.8, 0.265])

Here is the code for the goButton_Click event handler:

```
1 private void goButton_Click(object sender, EventArgs e)
2 {
3    // Constant for the maximum number
4    const int MAX_VALUE = 10;
5
6    // Loop counter
7    int number;
8
9    // Display the list of numbers and their squares.
10   for (number = 1; number <= MAX_VALUE; number++)
11   {
12      outputListBox.Items.Add("The square of " +
13         number + " is " + (number * number));
14   }
15 }
```

Let's take a closer look at the code:

+   - Line 4 declares an int constant named MAX_VALUE, set to the value 10. This is the maximum number that we will use to calculate a square.
+   - Line 7 declares an int variable named number. This variable is used both as a counter variable and in the calculation of squares.
+   - Line 10 is the beginning of a for loop. You can see from this line that the loop works in the following way:
+     Initialization: The number variable is initialized with the value 1.
+     Test: The expression number <= MAX_VALUE is tested at the beginning of each iteration.
+     Update: The expression number++ is executed at the end of each iteration.
+   - Since the MAX_VALUE constant is set to the value 10, the number variable will be assigned the values 1 through 10 as the loop iterates.
+   - Lines 12 and 13: This statement adds a line to the ListBox showing the current value of the number variable, and the square of that value.

# The for Loop Is a Pretest Loop

Because the for loop tests its Boolean expression before it performs an iteration, it is a pretest loop. It is possible to write a for loop in such a way that it will never iterate. Here is an example:

```
for (count = 6; count <= 5; count++)
{
   MessageBox.Show("Hello");
}
```