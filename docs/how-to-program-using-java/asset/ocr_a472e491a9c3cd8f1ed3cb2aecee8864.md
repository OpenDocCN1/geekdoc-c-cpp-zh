it will also correctly handle all others. This assumptions, and there are more even in this simple case, are necessary since it is rarely feasible to test a program with all its possible input values or combinations of input values. A final change in this test plan is the addition of the final column, this is just there to record the result of the tests.

# Boundary and typical values

A systematic plan is needed for choosing the values to be used in test cases. One possibility would be to just choosing random values⁴ but this could lead to carrying out too many or too few tests and could mean that the testing takes far too long or overlooks some important test cases. Something much more systematic is required. A system is needed that will allow testers to choose a small enough number of test cases so that they can actually carry out the test in a reasonable amount of time but which still gives them enough test cases to allow them to be confident that a program is correct.

There are basically two sorts of expected values that can be input to a program. Typical values are simply examples of those that the program is expected to process when it is running normally; testing with these is just a case of choosing a collection of typical values and assuming that if the program processes these all correctly it will also correctly process all other similar values.

Boundary values are more complicated. These are those that occur around a limit on the acceptable values. In the example above there is a lower boundary on the possible value for the number of ducks – it cannot be less than 0. The program should be tested with all boundary values and also the two values immediately surrounding each boundary. In the example there is an assumption that there is no upper boundary on the number of ducks, although there might well be in practice.

To help the tester, a test plan should also indicate the purpose of a particular test case – whether the value is typical or boundary. A full test plan for Cilla's Cricket Scheduling program might be:

| | Input | | Expected Outputs | | Pass? |
|---|---|---|---|---|---|
| | ducks | teams | teams | ducks left over | |
| 1 | Typical | 10 | 0 | 10 | |
| 2 | Typical | 65 | 5 | 10 | |
| 3 | Typical | 100 | 9 | 1 | |
| 4 | Boundary | 0 | 0 | 0 | |
| 5 | Boundary | -1 | Error | Error | |
| 6 | Boundary | 1 | 0 | 1 | |

The other addition this time is numbers to index each test case. This is simply for ease of reference so that, for example, someone testing the program could