program will fail unless you write additional code to handle the mistake. However, if the user has a limited selection of buttons to click, no invalid entry can be made.

# Decision-Making Issues in GUI Programs

+   1. Event-driven programs can contain if, if...else, and switch statements.
+   2. Event-driven programs often require fewer coded decisions than console applications.
+   3. Event-driven programs always contain more automatic decisions determined by user-initiated events than programmer-coded decisions.

The false statement is #3. Event-driven programs might have any number of event-caused or programmer-caused decisions. However, event-driven programs can contain user-initiated events.

# You Do It

# Using if-else Statements

In the next steps, you will write a program that requires using multiple, nested if-else statements to accomplish its goal—determining whether any of the three integers entered by a user are equal.

# To create a program that uses nested if-else statements:

+   1. Open a new text file and write the first lines necessary for a CompareThreeNumbers class:
+   
+   using System;
+   public class CompareThreeNumbers
+   {

+   2. Begin a Main() method by declaring a string for input and three integers that will hold the input values.
+   
+   public static void Main()
+   {
+    string numberString;
+    int num1, num2, num3;

+   3. Add the statements that retrieve the three integers from the user and assign them to the appropriate variables.