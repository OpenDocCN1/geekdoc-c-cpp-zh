Enumerators and enum variables can be compared directly with integer values. For example, the following code displays the message “Sunday is equal to zero.”

```
1 If (Day.Sunday == 0)
2 {
3 MessageBox.Show("Sunday is equal to zero.");
4 }
```

# Using an enum Variable to Step through an Array’s Elements

Because enumerators represent integer values, they can be used in a loop to step through the elements of an array. For example, look at the following code:

```
1 decimal[] sales = { 1000, 2000, 3000, 4000,
2 5000, 6000, 7000 };
3
4 for (Day dayCount = Day.Sunday; dayCount <= Day.Saturday; dayCount++)
5 {
6 MessageBox.Show("Sales for " + dayCount + " were " +
7 sales[(int)dayCount].ToString("C") );
8 }
```

Lines 1 and 2 create a decimal array named sales. The for loop that begins in line 4 uses an enum variable name dayCount as its counter variable. Notice the following about the loop:

+   * The dayCount variable is initialized with the value Day.Sunday.
+   * The loop iterates as long as dayCount is less than or equal to Day.Saturday.
+   * At the end of each iteration, dayCount is incremented.

In line 7 the expression (int)dayCount is used as an array subscript. As the loop executes, it displays the following messages:

+   * "Sales for Sunday were $1,000.00"
+   * "Sales for Monday were $2,000.00"
+   * "Sales for Tuesday were $3,000.00"
+   * "Sales for Wednesday were $4,000.00"
+   * "Sales for Thursday were $5,000.00"
+   * "Sales for Friday were $6,000.00"
+   * "Sales for Saturday were $7,000.00"

# Checkpoint

8.23 Look at the following declaration:

```
enum Flower { Rose, Daisy, Petunia }
```

+   a. What is the name of the data type?
+   b. In memory, what value will be stored for the enumerator Flower.Rose? For Flower.Daisy? For Flower.Petunia?
+   c. Write a statement that declares a variable of this enumerated type. The variable should be named flora. Initialize the variable with the Flower.Petunia enumerator.

8.24 What method do you use to display the string value of an enumerator?

8.25 How can you get the integer value of an enumerator?