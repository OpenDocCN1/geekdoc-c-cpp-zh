![](bbox=[0.155, 0.065, 0.605, 0.205])

# Figure 2-21 Output of DemoEscapeSequences program

# Writing a Program that Accepts User Input

In the next steps, you will write an interactive program that allows the user to enter two integer values. The program then calculates and displays their sum.

To write the interactive addition program:

+   1. Open a new file in your editor. Type the first few lines needed for the Main() method of an InteractiveAddition class:
+      using System;
+      public class InteractiveAddition
+      {
+         public static void Main()
+         {
+      2. Add variable declarations for two strings that will accept the user's input values. Also, declare three integers for the numeric equivalents of the string input values and their sum.
+         string name, firstString, secondString;
+         int first, second, sum;
+      3. Prompt the user for his or her name, accept it into the name string, and then display a personalized greeting to the user, along with the prompt for the first integer value.
+         Console.Write("Enter your name....");
+         name = Console.ReadLine();
+         Console.Write("Hello {0}! Enter the first integer....", name);
+      4. Accept the user's input as a string, and then convert the input string to an integer.
+         firstString = Console.ReadLine();
+         first = Convert.ToInt32(firstString);
+      5. Add statements that prompt for and accept the second string and convert it to an integer.
+         Console.Write("Enter the second integer....");
+         secondString = Console.ReadLine();
+         second = Convert.ToInt32(secondString);