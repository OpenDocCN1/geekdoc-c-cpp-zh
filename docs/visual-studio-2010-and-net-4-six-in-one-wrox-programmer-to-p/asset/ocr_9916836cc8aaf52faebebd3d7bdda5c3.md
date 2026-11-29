# Flowcharts in WF 4.0

Now, let's create a flowchart-based workflow that checks whether an integer number is a prime number. Although this is not a typical application of a workflow, this example can be helpful when learning about the Flowchart activity.

Create a new Workflow Console Application and name it PrimeWorkflow. Add a new code file to the project, name it TestResult.cs, and define the following enumerated type:

```
namespace PrimeWorkflow
{
    public enum TestResult
    {
        NotTested,
        Prime,
        NonPrime
    }
}
```

The algorithm will return NotTested if the input argument is greater than 1 billion. If it is less, Prime or NonPrime will be returned according to the test. Build the project right now — it will be important in a future step.

The check is very simple. Let's try to divide the number with a few prime numbers (from 2 to 31). If the number can be divided with the prime number without a remainder, it cannot be a prime number. For demonstration purposes, the workflow will be extended to count the number of different primes that divide the argument, and it will display a few messages according this counter.

# Adding a Flowchart to the Workflow

Open the Workflow1.xaml file and drag a Flowchart activity (located in the Flowchart tab) to the design surface. This activity will display a simple Start state representing the entry point of this activity.

Add an In32 input argument to the workflow and name it NumberToTest. Add an outpout argument, and name it IsPrime. Click the Argument Type column and, in the drop-down list, select “Browse for Types.” A new dialog pops up. Expand the <Current project> node and its children unless you find the TestResult node, then select it and close the dialog. If you had not built the project earlier, you would not be able to find the TestResult type there.

The algorithm will use two variables. Add the divisorsCount variable with a type of Int32, and another one, primeDividers, with the type of Int32[]. For the latter variable, select the “Array of [T]” from the Variable type column, and then select Int32 from the dialog that pops up.

# Adding a FlowDecision Activity

Drag a FlowDecision activity to the Flowchart beneath the Start point. Set its properties to the following values:

+   > Condition: NumberToTest > 1000000000
+   > FalseLabel: Testable
+   > TrueLabel: Too big to test