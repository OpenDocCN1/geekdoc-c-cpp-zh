# 2.6.3 Characteristics of algorithms

In previous discussions of example algorithms, careful readers may have noticed that there exist restrictions on the three key elements of algorithms. They are called “characteristics of algorithms” as shown in Figure 2.40. Finiteness, definiteness, and effectiveness are restrictions or requirements on how algorithm implements functionalities required.

![](bbox=[0.17, 0.26, 0.89, 0.35])

Figure 2.40: Characteristics of algorithms.

+   (1) Input: An algorithm has zero or more inputs, which are taken from the information of the problem to solve. An algorithm can have zero input in special cases. For example, no input data are needed when solving an equation following specified procedures and conditions.
+   
+   (2) Output: An algorithm has one or more output (an algorithm must have at least one input). The outputs are determined by functionalities required.
+   
+   (3) Finiteness: An algorithm must always terminate after a finite number of steps (for any valid input) and such step must be completed in finite time. In contrast to the same concept in mathematics, the finiteness of algorithms means they are reasonable and acceptable in applications.
+   
+   (4) Definiteness: Each step of an algorithm must be precisely defined without ambiguity. Identical input should generate identical output under all circumstances.
+   
+   (5) Effectiveness: The operations in an algorithm can be done by finite basic steps that are already implemented.

# 2.6.4 Characteristics of good algorithms

There can be multiple solutions to the same problem. To assess these solutions, we need a standard. A generally acknowledged standard is that a good algorithm needs to have the following features in addition to five characteristics of algorithms.

+   (1) Correctness
+   
+   The fundamental goal of algorithm design is that algorithms should have required functionalities. “Correctness” may refer to many things, but they can generally be sorted into the following four categories: