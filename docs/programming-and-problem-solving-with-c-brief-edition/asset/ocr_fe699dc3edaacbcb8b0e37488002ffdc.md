# Testing and Debugging

In Chapter 1, we discussed the problem-solving and implementation phases of computer programming. Testing is an integral part of both phases. Here, we test both phases of the process used to develop the BMI program. Testing in the problem-solving phase is done after the solution is developed but before it is implemented. In the implementation phase, we do testing after the algorithm is translated into a program, and again after the program has compiled successfully. The compilation itself constitutes another stage of testing that is performed automatically.

# Testing in the Problem-Solving Phase: The Algorithm Walk-Through

# Determining Preconditions and Postconditions

Precondition An assertion that must be true before a module begins executing. Postcondition An assertion that should be true after a module has executed.

To test during the problem-solving phase, we do a walk-through of the algorithm. For each module in the functional decomposition, we establish an assertion called a precondition and another called a postcondition. A precondition is an assertion that must be true before a module is executed for the module to execute correctly. A postcondition is an assertion that should be true after the module has executed, if it has done its job correctly. To test a module, we “walk through” the algorithm steps to confirm that they produce the required postcondition, given the stated precondition.

Our algorithm has five modules: the main module, Get Data, Test Data, Calculate BMI, and Print Message Indicating Status. Usually there is no precondition for a main module. Our main module’s postcondition is that it outputs the correct results, given the correct input. More specifically, the postcondition for the main module is as follows:

+   The computer has input two real values into weight and height.

+   If the input is invalid, an error message has been printed; otherwise, the body mass index has been calculated and an appropriate message has been printed based on the result.

Because Get Data is the first module executed in the algorithm and because it does not assume anything about the contents of the variables it is about to manipulate, it has no precondition. Its postcondition is that it has input two real values into weight and height.

The precondition for module Test Data is that weight and height have been assigned meaningful values. Its postcondition is that dataAreOK contains true if the values in weight and height are non-negative; otherwise, dataAreOK contains false.

The precondition for module Calculate BMI is that weight and height contain meaningful values. Its postcondition is that dataAreOK contains the evaluation of the BMI formula (weight • 703 / (height • height)).

The precondition for module Print Message Indicating Status is that dataAreOK contains the result of evaluating the BMI formula. Its postcondition is that appropriate documentation and the value in dataAreOK have been printed, along with the messages: “Underweight: Have a milk shake.” if the BMI is less than 20; “Normal: Have a glass of milk.” if the value is less than or equal to 26; “Overweight: Have a glass of ice tea.” if the value is less than or equal to 30; and “Obese: See your doctor.” if the value is greater than 30.

The module preconditions and postconditions are summarized in the following table. In the table, we use AND with its usual meaning in an assertion—the logical AND operation. Also, a phrase like “someVariable is assigned” is an abbreviated way of asserting that someVariable has already been assigned a meaningful value.