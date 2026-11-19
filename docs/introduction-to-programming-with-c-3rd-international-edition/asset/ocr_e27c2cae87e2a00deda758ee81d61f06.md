The maximum between 5 and 2 is 5

| Line# | i | j | k | num1 | num2 | result |
|---|---|---|---|---|---|---|
| 19 | 5 | | | | | |
| 20 | | 2 | | | | |
| 7 | | | | 5 | 2 | undefined |
| 10 | | | | | | 5 |
| 21 | | | 5 | | | |

This program contains the max function and the main function. The main function is just like any other function except that it is invoked by the operating system to execute the program. All other functions must be executed by function call statements.

A function must be defined before it is invoked. Since the max function is invoked by the main function, it must be defined before the main function.

When the max function is invoked (line 21), variable i’s value 5 is passed to num1, and variable j’s value 2 is passed to num2 in the max function. The flow of control transfers to the max function. The max function is executed. When the return statement in the max function is executed, the max function returns the control to its caller (in this case the caller is the main function). This process is illustrated in Figure 6.2.

![](bbox=[0.106, 0.525, 0.735, 0.715])

FIGURE 6.2 When the max function is invoked, the flow of control transfers to it. Once the max function is finished, it returns control to the caller.

Each time a function is invoked, the system creates an activation record (also called an activation frame) that stores its arguments and variables for the function and places the activation record in an area of memory known as a call stack. A call stack is also known as an execution stack, runtime stack, or machine stack, and is often shortened to just “the stack.” When a function calls another function, the caller’s activation record is kept intact and a new activation record is created for the new function call. When a function finishes its work and returns control to its caller, its activation record is removed from the call stack.

A call stack stores the activation records in a last-in, first-out fashion. The activation record for the function that is invoked last is removed first from the stack. Suppose function m1 calls function m2, and then m2 calls m3. The runtime system pushes m1’s activation record into the