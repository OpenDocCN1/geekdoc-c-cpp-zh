# ## Summary

Using logical expressions is a way of asking questions while a program is running. The program evaluates each logical expression, producing the value true if the expression is true or the value false if the expression is not true.

The If statement allows you to take different paths through a program based on the value of a logical expression. The If-Then-Else statement is used to choose between two courses of action; the If-Then statement is used to choose whether to take a particular course of action. The branches of an If-Then or If-Then-Else can be any statement, simple or compound. They can even be other If statements.

The algorithm walk-through requires us to define a precondition and a postcondition for each module in an algorithm. Then we need to verify that those assertions are true at the beginning and end of each module. By testing our design in the problem-solving phase, we can eliminate errors that can be more difficult to detect in the implementation phase.

An execution trace is a way of finding program errors once we've entered the implementation phase. It's a good idea to trace a program before you run it, so that you have some sample results against which to check the program's output. A written test plan is an essential part of any program development effort.

# ## Quick Check Answers

+   5.1.1 It allows the computer to choose between alternative courses of action, depending on a test of certain conditions. 5.1.2 The order in which statements are executed in a program. 5.1.3 sequential 5.1.4 selection or branching control structure. 5.2.1 true and false. 5.2.2 temperature > 32 5.2.3 5.2.4 logical values and logical operations. 5.2.5 x = 1, y = 5
+   5.3.1 if (temperature > 32)
+   cout << "Above freezing.";

+   5.3.2 if (temperature > 32 && temperature < 212 && fahrenheit)
+   cout << "In range.";
+   5.3.3 Because only one branch can choose to execute either of them depending on the circumstances. 5.3.4 It must evaluate to a bool data type.
+   5.4.1 It allows the computer to select among any number of alternative courses of action.
+   5.4.2 if (temperature < 32)
+   cout << "Below freezing.";
+   else if (temperature == 32)
+   cout << "Freezing.";
+   else if (temperature < 212)
+   cout << "Above freezing and below boiling.";
+   else
+   cout << "Boiling and above.";

+   5.4.3 cout << "Boiling and above.";
+   A nested control structure. 5.4.4 A multiway branch 5.4.5 The dangling else problem.
+   5.5.1 temperature > 32 && temperature < 212 && fahrenheit
+   5.5.2 &&, ||, ! 5.5.3 (a == b || b == c > d) 5.5.4 failed | grade <= 50.0); 5.5.5 From left to right
+   5.5.6 >> & 28 x &= 1 75.61 if (cin). 5.6.2 Testing the state of the stream 5.6.3 Your program will quietly continue to execute and ignore any input/output operations on the file.

# ## Exam Preparation Exercises

+   1. Define the term "flow of control."
+   2. The values true and false are keywords in C++. True or false?
+   3. The "equals or greater" operator in C++ is written =>. True or false?
+   4. Why is it that 'A' < 'B' and 'a' < 'b' are both true, but 'a' < 'B' is false?