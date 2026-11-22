# DATA REQUIREMENTS

# Problem Constant

PI 3.14159

# Problem Input

radius /* radius of a circle */

# Problem Outputs

area /* area of a circle */
circum /* circumference of a circle */

# Relevant Formulas

area of a circle = π × radius²
circumference of a circle = 2π × radius

# DESIGN

After identifying the problem inputs and outputs, list the steps necessary to solve the problem. Pay close attention to the order of the steps.

# INITIAL ALGORITHM

+   1. Get the circle radius.
+   2. Calculate the area.
+   3. Calculate the circumference.
+   4. Display the area and the circumference.

# ALGORITHM REFINEMENTS

Next refine any steps that do not have an obvious solution (steps 2 and 3).

# Step 2 Refinement

2.1 Assign PI * radius * radius to area.

# Step 3 Refinement

3.1 Assign 2 * PI * radius to circum.

# IMPLEMENTATION

Figure 3.2 shows the C program so far. The main function lists the initial algorithm and its refinements as comments. To write the final program, convert the refinements (steps 2.1 and 3.1) to C and write C code for the undefined steps (steps 1 and 4). Figure 3.3 shows the final program.