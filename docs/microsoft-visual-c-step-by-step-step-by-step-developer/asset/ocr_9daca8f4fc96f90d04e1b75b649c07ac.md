# # Trying code and catching exceptions

It's very difficult to ensure that a piece of code always works as expected. Failures can occur for numerous reasons, many of which are beyond your control as a programmer. Any applications that you write must be capable of detecting failures and gracefully handling them, either by taking the appropriate corrective actions or, if that's not possible, by reporting the reasons for the failure in the clearest possible way to the user.

Errors can happen at any time. Using traditional techniques to manually add error-detecting code around every statement is cumbersome, time-consuming, and itself error-prone. You can also lose sight of the main flow of an application if each statement requires contorted error-handling logic to manage each possible error that can occur at every stage.

Fortunately, C# makes it easy to separate the error-handling code from the code that implements the primary logic of a program by using exceptions and exception handlers. To write exception-aware programs, you need to do two things:

+   - Write your code within a try block (try is a C# keyword). When the code runs, it attempts to execute all the statements in the try block, and if none of the statements generates an exception, they all run, one after the other, to completion. However, if an error condition occurs, execution jumps out of the try block and into another piece of code designed to catch and handle the exception: a catch handler.

+   - Write one or more catch handlers (catch is another C# keyword) immediately after the try block to handle any possible error conditions. A catch handler is intended to capture and handle a specific type of exception. You can have multiple catch handlers after a try block, each one designed to trap and process a specific exception. This enables you to provide different handlers for the different errors that could arise in the try block. If any one of the statements within the try block causes an error, the runtime throws an exception. The runtime then examines the catch handlers after the try block and transfers control directly to the first matching handler.

Here's an example of a try block that contains code that attempts to convert strings that a user has typed in some boxes on a form to integer values. The code then calls a method to calculate a value and writes the result to another box. Converting a string to an integer requires that the string contain a valid set of digits and not some arbitrary sequence of characters. If the string contains invalid characters, the int.Parse method throws a FormatException and execution transfers to the corresponding catch handler. When the catch handler finishes, the program continues with the first statement that follows the handler. (If no handler corresponds to the exception, the exception is said to be unhandled; this situation will be described shortly.)

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculate(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
```