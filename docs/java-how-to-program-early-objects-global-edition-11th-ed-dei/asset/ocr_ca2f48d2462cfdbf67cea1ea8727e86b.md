# Local Variables in Method main

Line 8 declares and initializes Scanner variable input, which is used to read values entered by the user. Lines 11, 12, 17 and 23 declare local variables total1, gradeCounter, grade and average, respectively, to be of type int. Variable grade stores the user input.

These declarations appear in the body of method main. Recall that variables declared in a method body are local variables and can be used only from the line of their declaration to the closing right brace of the method declaration. A local variable's declaration must appear before the variable is used in that method. A local variable cannot be accessed outside the method in which it's declared. Variable grade, declared in the body of the while loop, can be used only in that block.

# Initialization Phase: Initializing Variables total and gradeCounter

The assignments (in lines 11–12) initialize total1 to 0 and gradeCounter to 1. These initializations occur before the variables are used in calculations.

# Common Programming Error 4.3

Using the value of a local variable before it's initialized results in a compilation error. All local variables must be initialized before their values are used in expressions.

# Error-Prevention Tip 4.3

Initialize each total and counter, either in its declaration or in an assignment statement. Totals are normally initialized to 0. Counters are normally initialized to 0 or 1, depending on how they're used (we'll show examples of when to use 0 and when to use 1).

# Processing Phase: Reading 10 Grades from the User

Line 15 indicates that the while statement should continue looping (also called iteration) as long as gradeCounter's value is less than or equal to 10. While this condition remains true, the while statement repeatedly executes the statements between the braces that delimit its body (lines 15–20).

Line 16 displays the prompt "Enter grade: ". Line 17 reads the grade entered by the user and assigns it to variable grade. Then line 18 adds the new grade entered by the user to total1 and assigns the result to total1, which replaces its previous value.

Line 19 adds 1 to gradeCounter to indicate that the program processed a grade and is ready to input the next grade from the user. Incrementing gradeCounter eventually causes it to exceed 10. Then the loop terminates, because its condition (line 15) becomes false.

# Termination Phase: Calculating and Displaying the Class Average

When the loop terminates, line 23 performs the averaging calculation and assigns its result to the variable average. Line 26 uses System.out's print method to display the text "Total of all 10 grades is " followed by variable total1's value. Line 27 then uses printf to display the text "Class average is " followed by variable average's value. When execution reaches line 28, the program terminates.

Notice that this example contains only one class, with method main performing all the work. In this chapter and Chapter 3, you've seen examples consisting of two classes—one containing instance variables and methods that perform tasks using those variables and one containing method main, which creates an object of the other class and calls its methods. Occasionally, when it does not make sense to try to create a reusable class to