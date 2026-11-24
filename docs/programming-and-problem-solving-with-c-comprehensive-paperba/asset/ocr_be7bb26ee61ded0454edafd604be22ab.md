We now have verified that the main (Level 0) module is correct, assuming the Level 1 modules are correct. The next step is to examine each module at Level 1 and answer this question: If the Level 2 modules (if any) are assumed to be correct, does this Level 1 module do what it is supposed to do? We simply repeat the walk-through process for each module, starting with its particular precondition. In this example, there are no Level 2 modules, so the Level 1 modules must be complete.

Get Data correctly reads in two values—weight and height—thereby satisfying its postcondition. (The next refinement is to code this instruction in C++. Whether it is coded correctly is not an issue in this phase; we deal with the code when we perform testing in the implementation phase.)

Test Data checks whether both variables contain nonnegative values. The if condition correctly uses OR operators to combine the relational expressions so that if either of them is true, the then-clause is executed. It thus assigns false to dataAreOK if either of the numbers is negative; otherwise, it assigns true. The module, therefore, satisfies its postcondition.

Calculate BMI evaluates the BMI formula: weight · 703 / (height · height). The required postcondition, therefore, is true. But what if the value of height is 0? Oh, dear! We checked that the inputs are nonnegative, but forgot that height is used as a divisor and thus cannot be 0. We'll need to fix this problem before we release this program for general use.

Print Message Indicating Status outputs the value in bodyMassIndex with appropriate documentation. It then compares the result to the standards and prints the appropriate interpretation. “Underweight: Have a milk shake.” is printed if the value is less than 20; “Normal: Have a glass of milk.” is printed if the value is less than or equal to 26; “Overweight: Have a glass of iced tea.” is printed if the value is less than or equal to 30; and “Obese: See your doctor.” is printed if the value is greater than 30. Thus the module satisfies its postcondition.

Once we've completed the algorithm walk-through, we have to correct any discrepancies and repeat the process. When we know that the modules do what they are supposed to do, we start translating the algorithm into our programming language.

A standard postcondition for any program is that the user has been notified of invalid data. You should validate every input value for which any restrictions apply. A data-validation if statement tests an input value and outputs an error message if the value is not acceptable. (We validated the data when we tested for negative scores in the BMI program.) The best place to validate data is immediately after it is input. To satisfy the data-validation postcondition, the algorithm should also test the input values to ensure that they aren't too large or too small.

# Testing in the Implementation Phase

Now that we've talked about testing in the problem-solving phase, we turn to testing in the implementation phase. In this phase, you need to test at several points.

# Code Walk-Through

After the code is written, you should go over it line by line to be sure that you've faithfully reproduced the algorithm—a process known as a code walk-through. In a team programming situation, you ask other team members to walk through the algorithm and code with you, to double-check the design and code.

# Execution Trace

You also should take some actual values and hand-calculate what the output should be by doing an execution trace (or hand trace). When the program is executed, you can use these same values as input and check the results.