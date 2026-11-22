# Calls

Now we discuss two very important instructions that make the implementation of C and C++ function calls much easier. They are called CALL and RET. Picture x86.9.7 shows instructions in memory and corresponding values of EIP and ESP registers.

![](bbox=[0.109, 0.203, 0.883, 0.576])

Picture x86.9.7

We see that CALL instruction pushes the current value of EIP to the stack and changes EIP to point to another memory address. Then the program execution continues from the new location. RET instruction pops the saved EIP value from the stack to EIP register. Then the program execution resumes at the memory location after CALL instruction.