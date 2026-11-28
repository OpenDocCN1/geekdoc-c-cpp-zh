# Figure 5-6 Flowchart for the while Loop

![](bbox=[0.33, 0.115, 0.73, 0.265])

# The while Loop Is a Pretest Loop

The while loop is known as a pretest loop, which means it tests its condition before performing an iteration. Because the test is done at the beginning of the loop, you usually have to perform some steps prior to the loop to make sure that the loop executes at least once. Notice the declaration of the count variable in the while Loop Demo program:

```
int count = 1;
```

The count variable is initialized with the value 1. If count had been initialized with a value that is greater than 5, as shown in the following program sample, the loop would never execute:

```
1 private void goButton_Click(object sender, EventArgs e)
2 {
3     // Declare a variable to count the loop iterations.
4 
5     int count = 6;
6 
7     // This loop will never iterate!
8     while (count <= 5)
9     {
10        // Display the message box.
11        MessageBox.Show("Hello");
12 
13        // Add one to count.
14        count = count + 1;
15     }
```

An important characteristic of the while loop is that the loop will never iterate if the Boolean expression is false to start with. If you want to be sure that a while loop executes the first time, you must initialize the relevant data in such a way that the Boolean expression starts out as true.

# Counter Variables

In the while Loop Demo application, the variable count is initialized with the value 1, and then 1 is added to the variable count during each loop iteration. The loop executes as long as count is less than or equal to 5. The variable count is used as a counter variable, which means it is regularly incremented in each loop iteration. In essence, the counter variable keeps count of the number of iterations the loop has performed. Counter variables are commonly used to control the number of times that a loop iterates.

Tutorial 5-1 will give you some practice writing a loop and using a counter variable. In the tutorial, you will write a while loop that calculates the amount of interest earned by a bank account each month for a number of months.