| Calculate BMI | height are assigned values. | bodyMassIndex contains the evaluation of the BMI formula. |
| :--- | :--- | :--- |
| Print Message | bodyMassIndex contains the evaluation of the BMI formula. | The value of bodyMassIndex has been printed, along with a message interpreting the value. |

# Performing the Algorithm Walk-Through

Now that we've established the preconditions and postconditions, we walk through the main module. At this point, we are concerned only with the steps in the main module, so for now we assume that each lower-level module executes correctly. At each step, we must determine the current conditions. If the step is a reference to another module, we must verify that the precondition of that module is met by the current conditions.

We begin with the first statement in the main module. Get Data does not have a precondition, and we assume that Get Data satisfies its postcondition that it correctly inputs two real values into weight and height.

The precondition for module Test Data is that weight and height are assigned values. This must be the case if Get Data's postcondition is true. Again, because we are concerned only with the step at Level 0, we assume that Test Data satisfies its postcondition that dataAreOK contains true or false, depending on the input values.

Next, the If statement checks to see if dataAreOK is true. If it is, the algorithm performs the then-clause. Assuming that Calculate BMI correctly evaluates the BMI formula and that Print Message Indicating Status prints the result and the appropriate message (remember, we're assuming that the lower-level modules are correct for now), then the If statement's then-clause is correct. If the value in dataAreOK is false, the algorithm performs the else-clause and prints an error message.

We now have verified that the main (Level 0) module is correct, assuming the Level 1 modules are correct. The next step is to examine each module at Level 1 and answer this question: If the Level 2 modules (if any) are assumed to be correct, does this Level 1 module do what it is supposed to do? We simply repeat the walk-through process for each module, starting with its particular precondition. In this example, there are no Level 2 modules, so the Level 1 modules must be complete.