
| PE 4-15.c | Output window |
|---|---|
| 39 { | |
| 40 sub = aug_matrix[row][j]; | |
| 41 for(col=0; col<order; col++) | |
| 42 if(row!=i) | |
| 43 { | |
| 44 aug_matrix[row][col]-=sub*aug_matrix[i][col]; | |
| 45 } | |
| 46 } | |
| 47 } | |
| 48 } | |
| 49 printf("Inverse of the matrix is:\n"); | |
| 50 for(i=0;i<order;i++) /* Printing the inverse of the matrix */ | |
| 51 { | |
| 52 for(j=0;j<order;j++) | |
| 53 printf("%5.2f ",aug_matrix[i][j+3]); | |
| 54 printf("\n"); | |
| 55 } | |
| 56 } | |
| 57 else /* if determinant is zero, print that inverse does not exist */ | |
| 58 printf("Inverse does not exist"); | |
| 59 } | |

## Test Yourself

- 1. Fill in the blanks in each of the following:
  - a. An array is used for the storage of ______ data.
  - b. The array index in C language starts with ______.
  - c. The elements of an array are always stored in ______ memory locations.
  - d. The size specifier in an array declaration must be a compile time expression of ______ type.
  - e. The elements of an array can be accessed by using ______ operator.
  - f. The object pointed to by a pointer can be indirectly accessed by using ______ operator.
  - g. The expression equivalent to the expression arr[5][4], where arr is an integer array is ______.
  - h. The biggest advantage of arrays is their ______ capabilities.
  - i. In an expression, if the number of subscripts used with the array is less than the dimensions of the array, the expression always refers to a/an ______.
  - j. The comparison of two null pointers always results in ______.

- 2. State whether each of the following is true or false. If false, explain why.
  - a. In an array declaration, the number of initializers in the initialization list should be less than or at most equal to the value of size specifier.
  - b. The index of an array must be a positive integer greater than zero.
  - c. A pointer variable can be initialized with a constant value zero.
  - d. A pointer to any type of object can be assigned to a pointer of type void* without explicit type casting.
  - e. A void pointer can be assigned to a pointer variable without explicit type casting.
  - f. The name of the array refers to the base address of the complete array.
  - g. The size of an array cannot be changed at the run time.
  - h. If the size specifier is not mentioned in an array declaration, the size of the array is automatically initialized to a single element.
  - i. Multi-dimensional arrays in C are stored in the memory using column major order of storage.
  - j. The declaration statement int *a[10]; declares a as a pointer to an integer array of 10 elements.

- 3. Programming exercises:
  - a. Write a C program to find the sum of all the elements of an array.
  - b. An array consists of integers. Write a C program to count the number of elements less than, greater than and equal to zero.
  - c. Write a C program to check whether a given matrix is skew-symmetric or not.
  - d. Write a C program to extract lower-triangular matrix from a square matrix.
  - e. Write a C program that returns the position of the largest element in an array.
  - f. In a class there are twenty students and each student undergoes five courses. Write a C program to find out the average marks secured by each student and the overall average of the class.

## FUNCTIONS

### Learning Objectives

In this chapter, you will learn about:

- Functions
- Advantages of using functions
- Classification of functions as user-defined functions and library functions
- User-defined functions
- How to declare, define and call functions
- Way of increasing flexibility of functions
- Different ways of supplying inputs to a function
- return statement
- How to provide default inputs to a function
- Recursion and its use to solve problems
- Classification of recursion
- How recursion works
- Tower of Hanoi problem
- Function type and pointers to functions
- Array of function pointers
- Passing arrays and functions to functions
- Commonly used library functions
- Variable argument functions

## 5.1 Introduction

In the previous chapters, you have seen how to declare identifiers (Chapter 1), how to write expressions (Chapter 2) and how to write statements (Chapter 3). In this chapter, I will tell you how to group these components in a function so that these components can be reused in a program. I will describe the advantages of using functions, how to declare, define and call them. You will be familiarized with the methods of increasing flexibility of a function and different ways of passing inputs to a function. Finally, we will have a discussion about the advanced topics like pointers to functions, arrays of function pointers and passing functions to a function.

## 5.2 Functions

Most of the computer programs that solve real-world problems are much bigger and complex than the programs presented in the first few chapters. The existing software engineering practices used to develop such complicated programs work on the following principles:

- 1. Top-down design, modularization, stepwise refinement and bottom-up development: According to this principle, a complex problem should be modularized (i.e. divided) into sub-problems that are simpler, manageable and easier to solve as compared to the original problem. If the divided sub-problems are still complex and cannot be easily solved, they are further divided into sub-problems. Each level of division provides a refinement and simplicity to the problem. This process of modularization is carried out till the sub-problems are simple enough and can be easily solved. The solutions for these simple problems are then developed and merged to provide a solution for the overall complex problem. This approach of problem solving is also known as ‘divide-and-conquer strategy’. This strategy is practically followed in real life whereby a senior officer responsible for the execution of a work divides the work among his subordinates. The subordinate officers may further divide the assigned work among their sub-ordinates, get the work done and report back to their senior officer. This hierarchical division of work is shown in Figure 5.1.

![](img/3d14756609e8eafda95ec23c7624d706_274_0.png)

Figure 5.1 | Hierarchical division of work

Thus, in this approach of solution development, a solution to the given problem is thought of at an abstract level. This abstract solution is divided into modules, and each level of division refines the solution by adding details to the divided modules. The process of division is carried out till the divided modules are well defined and simple enough to be generated (i.e. coded). The functionality of each module is kept in a separate function. These functions are relatively independent of each other and interact with each other to provide a solution to the overall problem.

- 2. ‘Don’t reinvent the wheel.’ Another important software engineering principle states that ‘Don’t reinvent the wheel.’ This means that the functionality that has already been developed should be reused instead of being developed again. Functions help a lot in realizing this principle. The commonly required functionality is developed and kept in standard libraries for the use in the form of library functions. In the previous chapters, we have used the input and output functionality by using scanf and printf library functions. The C standard library provides a rich set of functionality for performing the common mathematical calculations, string and character manipulations, input/output and other useful operations.

The above two software engineering principles give a hint about the importance and the need of functions. Several other advantages of modularizing a program into functions include:

- 1. Reduction in code redundancy
- 2. Enabling code reuse
- 3. Better readability
- 4. Information hiding
- 5. Improved debugging and testing
- 6. Improved maintainability

As already described in Chapter 1, a C program is made up of functions. Functions interact with each other to accomplish a particular task. They are classified according to the following criteria:

- 1. Based upon who develops the function
- 2. Based upon the number of arguments a function accepts

## 5.3 Classification of Functions

### 5.3.1 Based Upon who Develops the Function

Based upon who develops the function, functions are classified as:

- 1. User-defined functions
- 2. Library functions

#### 5.3.1.1 User-defined functions

User-defined functions are the functions that are defined (i.e. developed) by the user at the time of writing a program. The user develops the functionality by writing the body of the function. These functions are sometimes referred to as programmer-defined functions. Program 5-1 illustrates the use of user-defined functions add, sub and printfn.
