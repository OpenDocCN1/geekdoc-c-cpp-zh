![](bbox=[0.05, 0.02, 0.88, 0.46])

If we follow the flow of execution in the flowchart, we see that first the expression `employed == 'Y'` is tested. If this expression is false, there is no need to perform any other tests. We know that the customer does not qualify for the special interest rate. If the expression is true, however, we need to test the second condition. This is done with a nested decision structure that tests the expression `secondGrad == 'Y'`. If this expression is true, then the customer qualifies for the special interest rate. If this expression is false, however, the customer does not qualify. Program 4-11 shows the code that corresponds to the logic of the flowchart. It nests one `if/else` statement inside another one.

Program 4-11