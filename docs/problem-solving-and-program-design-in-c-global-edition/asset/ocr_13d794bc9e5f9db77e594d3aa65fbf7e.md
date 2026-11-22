macros is much easier to maintain than one written with constant values. For example, if we want to use different constant values in the water bill program in Fig. 4.8, we need to change only the constant macro definitions. However, if we inserted constant values directly in the statements, we would need to change any statements that manipulate the constant values.

# EXERCISES FOR SECTION 4.5

# Self-Check

+   1. Change the algorithm for function comp_use_charge assuming the fee is doubled for any gallons used in excess of 100,000. The basic fee is assessed for the first 100,000 gallons used.

+   2. Revise the flat-washer problem from Section 3.1 so that the user can compute the weight of a batch of circular or square washers. Give the algorithm with refinements. Draw a structure chart with data flow information for the new problem showing the relationship between the main program and its subproblems. Assume that the user can specify whether the washer type is circular or square.

# Programming

+   1. Write function comp_use_charge described in Self-Check Exercise 1.

# 4.6 More Problem Solving

# Data Flow Information in Structure Charts

In Fig. 4.7, the data flow information in the structure chart shows the inputs and outputs of each individual algorithm step. Data flow information is an important part of system documentation because it shows what program variables are processed by each step and the manner in which those variables are processed. If a step gives a new value to a variable, then the variable is considered an output of the step. If a step displays a variable's value or uses a variable in a computation without changing its value, the variable is considered an input to the step.

Figure 4.8 shows that a variable may have different roles for different subproblems in the algorithm. In the context of the original problem statement, previous and current are problem inputs (data supplied by the problem user). However, in the context of the subproblem “Get data,” the subproblem's task is to deliver values for previous and current to the main program; thus, previous and current are considered outputs from this step. In the context of the subproblem “Compute