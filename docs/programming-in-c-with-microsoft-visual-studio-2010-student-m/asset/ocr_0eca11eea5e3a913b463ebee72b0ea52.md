# Lab Scenario

![](bbox=[0.203, 0.153, 0.867, 0.513])

In an earlier project, you worked on the software for an engineering device that solved simultaneous equations by using Gaussian elimination. The functionality is fine, but the performance needs to be improved. Analysis has shown that the device frequently provides the same sets of input variables, so you have decided to add a caching capability.

# Exercise 1: Optimizing a Method by Caching Data

In this exercise, you will use a Hashtable collection to implement the memorization pattern in the Gaussian elimination method. When the calculation is complete, the result is stored in the Hashtable collection together with details of the parameters (the key will be a hash of the parameters, and the data will be a structure that holds the parameter values and the calculated result) before the method returns the result to the caller. If the method is called subsequently, the method first checks the Hashtable collection to determine whether the same parameter values have been used before. If they have, the method returns the result from the Hashtable collection rather than performing the lengthy, possibly time-consuming calculation.

The main tasks for this exercise are as follows: