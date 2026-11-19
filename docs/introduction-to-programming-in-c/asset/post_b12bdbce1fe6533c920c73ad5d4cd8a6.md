
message indicating that no data was entered. Another very important program output is an initial “help” or “prompt” to instruct the user regarding what data to enter and how to enter it.

## Initial Outputs:

- A “help” or “prompt.”
- A message including a display of the sum and the average.
- A message to indicate that no data was entered.

Once the inputs and outputs are ascertained, the designer determines if any internal variables or constants are required to support the program processing. In this program, a sum variable of type double-precision is required to accumulate the sum of the numbers entered. This variable must be initialized to zero. Beginning programmers often neglect this requirement with the result that the program produces a strange or unexpected sum. Also, in order to compute the average, the program must maintain an integer variable to serve as a counter, and this counter must be initialized to zero.

## Internal Variables and Constants:

- A double-precision sum, which is initialized to zero.
- An integer count, which is initialized to zero.

This completes the data analysis for this problem. However, the data analysis for a more complex problem might require additional review and refinement after the procedure analysis has been done.

## Procedure Analysis

Using the formalism of the beginning, middle, and end, we initially break the procedures into three major parts, which are more formally known as initialization, major processing, and termination. Initialization, as the name intends, provides the initial values of accumulating variables.

## Initialization:

- Move zero to the sum and to the count variables.
- Display initial “help” or “prompt” to the user’s output display device.

The hallmark of the major processing is that it consists of repetitious processing, which is either iteration (a loop) or recursion (a function that calls itself). In this problem, the major processing is to be provided in a loop, which will be terminated when the user enters the End-of-Input indicator. In this procedure, the user will be prompted to enter a number. Then, it will accept the user’s input. If the input is a number, add the number to the sum and increment the count by adding 1 to it.

## Major Processing:

- While user input is not End-of-Input
- Prompt the user to enter a number
- Accept the user's input
- Test if input value is End-of-Input
- Yes—Depart from loop and proceed to Termination
- No—Add number to sum, increment count and continue iteration

The termination produces the final outputs from the program. In this case, the user will see either the sum and average of the entered numbers or the message that no numbers were input. The decision of which output to display to the user is made by testing the count variable for zero.

## Termination:

- Test count variable for a value of zero
- Yes—display message that no numbers were entered.
- No—display sum and average with appropriate text to indicate what they represent.

The problem statement and these six indented pieces of the design analysis can be extracted and entered into a design document which can be provided for the initial programming effort.

## B.4.2 Example 2

A computer program is needed to calculate the factorial of a positive integer. The user will enter the number for which the factorial is desired. The factorial of a positive integer is the product of all of the integers from 1 up to and including the user's entered integer. (Note that this also is a standard statement for this problem, and the design analysis below will reveal additional considerations.)

## Solution

The solution to this problem has many similarities to that of the first problem. But, it has many differences as well.

## Data Analysis

Initially, there is one input, which is an integer number. There could also be zero numbers, if the user enters the End-of-Input indicator prior to entering any numbers.

## Initial Input:

An integer variable to receive an input number

The initial output that most people think of is the product of all positive integers from 1 up to and including the input number inclusive. Again, if the only user input is the End-of-Input indicator, the user may expect to see an output message indicating that no data was entered. An initial “help” or “prompt” to instruct the user regarding what data to enter and how to enter it is also an important output.

## Initial Outputs:

- A “help” or “prompt”
- A message including a display of the factorial product
- or
- A message to indicate that no data was entered

Once the inputs and outputs are ascertained, the designer determines if any internal variables or constants are required to support the program processing. In this program, a product variable of type integer is required to accumulate the product of the factorial. This variable must be initialized to 1.

Now we determine if any internal variables or constants are required to support the program processing. In this program, a count variable of type integer is required to provide the numbers multiplied into the product. This variable is initialized to 1 also. In addition, values of factorials can be quite large, and in many cases they can exceed the maximum size of an integer which is available on our system. Consequently, we need to use the largest integer value available on our system to test whether or not a computed value will exceed this largest integer.

## Internal Variables and Constants:

- An integer product, which is initialized to 1.
- An integer count, which is initialized to 1.
- An integer constant to represent the largest integer on our system.

## Procedure Analysis

Using the formalism of the beginning, middle, and end, we initially break the procedures into three parts, which are more formally known as initialization, major processing, and termination. In this example, the initialization contains more than in the previous example, and has more impact on the program’s processing. After initializing accumulator values and providing the initial “help” and “prompts” and accepting the user’s input value, the program must determine if the user entered an End-of-Input indicator. If the user has done this, the program skips the major processing and goes directly to display a no-input message.

## Initialization:

- Move 1 to the product and to the count variables.
- Display initial “help” or “prompt” to the user’s output display device
- Accept the user’s input integer value
- Test the input for End-of-input indicator
- Yes- provide a no-input message
- No—Proceed to Major Processing

Now for the repetition of the major processing, which is to be provided in a loop. The loop will use the count variable to produce the next multiplier for the product variable, which is done by incrementing the count for each pass through the loop until either the count exceeds the user’s input number or the product is about to exceed the maximum integer. We cannot allow the next multiplication if this is about to happen because the resulting product would have its high-order digits truncated, the number would overflow the amount of computer memory assigned to the product, and the high-order part of the overflow would be lost to truncation.

## Major Processing:

- While count less than user's entered integer
- Test if maximum integer divided by the current product
- is less than the current count
- Yes – Provide overflow message and terminate program run immediately.
- No – Multiply product by current count, increment count and continue iteration

If the user has not entered the End-of-Input indicator, the termination outputs the final value of the factorial from the program. In this case, the user will see either the factorial of the entered integer or the message that no numbers were input. The decision of which output to display to the user is made by testing for the presence of the End-of-Input indicator.

## Termination:

- Test for End-of-Input indicator
- Yes—display message that no integer data was entered
- No—display input integer and its factorial with appropriate text to indicate what they represent.

## Student Exercises

- 1. The student is encouraged to assemble the appropriate components of this design discussion into a design document for the program that would solve the problem in Example 2 above.
- 2. Design a program that will accept a word or phrase from the user's keyboard and will count the letters—uppercase and lowercase separately, digits, and punctuation. Then, at the program's termination, it will display the individual counts of each.
