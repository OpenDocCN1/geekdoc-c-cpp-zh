allows programmers to group statements together into modules, which are known in various programming languages as functions, procedures, methods, subprograms, subroutines, or simply routines. For example, you can create a module named printReturnAddress(), as shown in the sample code in Figure 1-4. The module name printReturnAddress() is followed by a set of empty parentheses for two reasons:

+   » Using the parentheses helps you identify printReturnAddress() as a module rather than a variable or other program component.

+   » You will learn shortly that in C++ (as well as in many other programming languages), parentheses are used when naming all modules.

In general, C++ programmers use the term "modules" when referring to methods. You will learn more generic term. You will learn more about functions later in this chapter.

![](bbox=[0.21, 0.32, 0.55, 0.45])

You can then change the customer billing program so it looks like the sample code in Figure 1-5. The shaded statement executes the entire printReturnAddress() module that performs the three actions listed in Figure 1-4.

![](bbox=[0.09, 0.57, 0.95, 0.76])

The program that includes the printReturnAddress() module is slightly shorter than the original program because three separate statements are summarized by a single module name. The use of the method name in the program represents a call to the method—using the method's name to cause execution of the statements within the method.

Modular programs are easier to read than nonmodular ones, because one descriptive group name represents an entire series of detailed steps. If more modules are created, the main program can