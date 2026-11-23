# Analysis:

Line 13: Every program starts with main() function.
Line 15: This is the first statement that will be executed. And we will get “main line 1” as output.
Line 16: fun1() is called. Before control goes to fun1() then next instruction that is address of line 17 is stored in the system stack.
Line 6: Control goes to fun1() function.
Line 8: This is the first statement inside fun1(), this will print “fun1 line 1” to output.
Line 9: fun2() is called from fun1(). Before control goes to fun2() address of the next instruction that is address of line 10 is added to the system stack.
Line 1: Control goes to fun2() function.
Line 3: “fun2 line 1” is printed to screen.
Line 10: When fun2 exits, control come back to fun1. Moreover, the program reads the next instruction from the stack, and line 10 is executed. And print “fun1 line 2” to screen.
Line 17: When fun1 exits, control comes back to the main function. Program reads the next instruction from the stack, line number 17 is executed, and finally “main line 2” is printed to screen.

# Points to remember:

+   1. Functions are implemented using a stack.
+   2. When a function is called the address of the next instruction is pushed into the stack.
+   3. When a function is finished the address of the execution is taken out of the stack.