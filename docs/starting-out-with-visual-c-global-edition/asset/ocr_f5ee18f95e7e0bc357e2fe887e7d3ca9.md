```
69     // Clear the TextBoxes, the endingBalanceLabel control,
70     // and the ListBox.
71     startingBalTextBox.Text = "";
72     monthsTextBox.Text = "";
73     endingBalanceLabel.Text = "";
74     detailListBox.Items.Clear();
75
76     // Reset the focus.
77     startingBalTextBox.Focus();
78 }
79
80     private void exitButton_Click(object sender, EventArgs e)
81     {
82         // Close the form.
83         this.Close();
84     }
85
86 }
```

# Infinite Loops

In all but rare cases, loops must contain a way to terminate within themselves. This means that something inside the loop must eventually make the loop’s Boolean expression false. The loop in Program 5-2 stops when the expression `count <= months` is false. If a loop does not have a way of stopping, it is called an infinite loop. An infinite loop continues to repeat until the program is interrupted. Infinite loops usually occur when the programmer forgets to write code inside the loop that makes the test condition false. In most circumstances, you should avoid writing infinite loops.

The following code sample demonstrates an infinite loop. In line 1, the `count` variable is declared and initialized with the value 1. The while loop that begins in line 5 executes as long as `count` is less than or equal to 5. There is no code inside the loop to change the `count` variable’s value, so the expression `count <= 5` in line 5 is always true. As a consequence, the loop has no way of stopping.

```
1   // Declare a variable to count the loop iterations.
2   int count = 1;
3
4   // How many times will this loop iterate?
5   while (count <= 5)
6   {
7       // Display the message box.
8       MessageBox.Show("Hello");
9   }
```

# Checkpoint

+   5.4 What is a loop iteration?
+   5.5 What is a counter variable?
+   5.6 What is a pretest loop?
+   5.7 Does the while loop test its condition before or after it performs an iteration?
+   5.8 What is an infinite loop?