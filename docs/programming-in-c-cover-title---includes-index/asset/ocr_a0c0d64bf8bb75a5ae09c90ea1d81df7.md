Thus, in this approach of solution development, a solution to the given problem is thought of at an abstract level. This abstract solution is divided into modules, and each level of division refines the solution by adding details to the divided modules. The process of division is carried out till the divided modules are well defined and simple enough to be generated (i.e. coded). The functionality of each module is kept in a separate function. These functions are relatively independent of each other and interact with each other to provide a solution to the overall problem.

+   2. ‘Don’t reinvent the wheel.’ Another important software engineering principle states that ‘Don’t reinvent the wheel.’ This means that the functionality that has already been developed should be reused instead of being developed again. Functions help a lot in realizing this principle. The commonly required functionality is developed and kept in standard libraries for the use in the form of library functions. In the previous chapters, we have used the input and output functionality by using scanf and printf library functions. The C standard library provides a rich set of functionality for performing the common mathematical calculations, string and character manipulations, input/output and other useful operations.

The above two software engineering principles give a hint about the importance and the need of functions. Several other advantages of modularizing a program into functions include:

+   1. Reduction in code redundancy
+   2. Enabling code reuse
+   3. Better readability
+   4. Information hiding
+   5. Improved debugging and testing
+   6. Improved maintainability

As already described in Chapter 1, a C program is made up of functions. Functions interact with each other to accomplish a particular task. They are classified according to the following criteria:

+   1. Based upon who develops the function
+   2. Based upon the number of arguments a function accepts

# ## 5.3 Classification of Functions

# ### 5.3.1 Based Upon who Develops the Function

Based upon who develops the function, functions are classified as:

+   1. User-defined functions
+   2. Library functions

# #### 5.3.1.1 User-defined functions

User-defined functions are the functions that are defined (i.e. developed) by the user at the time of writing a program. The user develops the functionality by writing the body of the function. These functions are sometimes referred to as programmer-defined functions. Program 5-1 illustrates the use of user-defined functions add, sub and printfn.