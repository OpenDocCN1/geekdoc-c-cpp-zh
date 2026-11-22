
places. You may neglect the fact that because the monthly payment must be rounded, the final payment will be slightly different. The formula for calculating monthly payment is given in Programming Project 1 of Chapter 3.

![](img/944e01ebbdc28f505e9d5f582696b394_684_0.png)

- 7. Develop a small airline reservation system. The database of flight information should be kept in a file of structures with the following components:
  - a. Flight number (including airline code)
  - b. City of departure
  - c. Destination
  - d. Date and time of departure
  - e. Date and time of arrival
  - f. Number of first-class seats still available
  - g. Number of first-class seats sold
  - h. Number of coach seats still available
  - i. Number of coach seats sold

Include in your program separate functions for creation, deletion, and update of flight records. Also, implement make_reservation and cancel_reservation functions.

- 8. Cooking recipes can be stored on a computer and, with the use of files, can be quickly referenced.
  - a. Write a function that will create a text file of recipes from information entered at the terminal. The format of the data to be stored is
    - 1. recipe type (dessert, meat, etc.)
    - 2. subtype (for dessert, use cake, pie, or cookies)
    - 3. name (e.g., German chocolate)
    - 4. number of lines in the recipe to follow
    - 5. the actual recipe
  - Item 3 should be on a separate line.
  - b. Write a function that will accept as parameters a file and a structured record of search parameter bounds, as was demonstrated in the Database Inquiry Case Study. The function should display all recipes satisfying the search parameters.

- 9. Write a program that prompts the user to enter the ASCII value of any one of the lowercase or uppercase characters. Once the user's input is taken, the program must print a table of ASCII values for all the lowercase or uppercase characters in a file called "ascii.txt" depending upon whether the user entered the ASCII value of a lowercase character or an uppercase character. If the ASCII value entered by the user does not represent any character, an appropriate error message must be displayed.

## Programming in the Large

### CHAPTER OBJECTIVES

- To learn how procedural abstraction helps the programmer separate concerns about what a function does from the details of how to code the function
- To understand how data abstraction enables us to describe what information is stored in an object and what operations we want to perform on the object without knowing the specifics of how the object's information is organized and represented
- To learn how to create your own personal library with a separate header file and implementation file and to understand what should be stored in each file
- To understand the purpose of different storage classes in C
- To learn how to use conditional compilation to prevent multiple declarations of the identifiers in a header file
- To learn how to use multidimensional arrays for storing tables of data
- To learn how to declare parameters for function main and how to pass data such as file names through command-line arguments
- To learn how to define macros with parameters and understand what happens when a macro is expanded

In this chapter, we examine the special difficulties associated with the development of large software systems. We explore how separating our expression of what we need to do from how we actually plan to accomplish it reduces the complexity of system development and maintenance (upkeep). This chapter introduces C's facilities for formalizing this separation of concerns.

We study how to define flexible macros that help to make a program more readable as well as easier to maintain. This chapter describes the storage classes of variables and functions we have been using along with some additional storage classes that may be useful in large program development. We also investigate how to build a library of reusable code from functions developed for specific contexts. We meet additional preprocessor directives that allow us to format libraries so they are easy to include in any combination.

### 12.1 Using Abstraction to Manage Complexity

Up to this point in your study of programming, you have been primarily concerned with writing relatively short programs that solve individual problems, but otherwise have little general use. In this chapter, we focus on the design and maintenance of large-scale programs. We discuss how to modularize a large project so that individual pieces can be implemented by different programmers at different times. We also see how to write software modules in ways that simplify their reuse in other projects.

### Procedural Abstraction

When a team of programmers is assigned the task of developing a large software system, they must have a rational approach to breaking down the overall problem into solvable chunks. Abstraction is a powerful technique that helps problem solvers deal with complex issues in a piecemeal fashion. The dictionary defines abstraction as the process of separating the inherent qualities or properties of something from the actual physical object to which they belong. One example of the use of abstraction is the representation of a program variable (for example, velocity) by a storage location in memory. We don't have to know anything about the physical structure of memory in order to use such a variable in programming.

**procedural abstraction** separation of what a function does from the details of how the function accomplishes its purpose

In this text, we have applied aspects of two types of abstraction to program development. First, we practiced procedural abstraction, which is the philosophy that function development should separate the concern of what is to be achieved by a function from the details of how it is to be achieved. In other words, you can specify what you expect a function to do and then use that function in the design of a problem solution before you know how to implement the function. For example, in Chapter 11, when we tackled our database inquiry problem, our initial algorithm was one that could lead directly to an outline of a program fragment that identifies three functions representing the major steps of a solution. The following outline defers the details of parameter lists and use of function values.

| Initial Algorithm | Program Outline |
|---|---|
| 1. Open inventory file. | fopen( . . . ) |
| 2. Get the search parameters. | get_params( . . . ) |
| 3. Display all products that satisfy the search parameters. | display_match( . . . ) |

In this example of procedural abstraction, we see that what one of the functions must accomplish (i.e., open a file) corresponds to the purpose of a library function we have studied. Reuse of this existing function means that we never have to concern ourselves with the details of how this task is accomplished. Clearly, the availability of powerful libraries of functions is of significant benefit in reducing the complexity of large systems. As we have already seen, the use of such libraries is a fundamental feature of the C programming language.

In the example shown, the other two functions identified in this first level of procedural abstraction are excellent candidates for assignment to separate members of a program development team. Once the purpose and parameter lists of each function are spelled out, neither developer will have any need to be concerned about the details of how the other member carries out the assigned task.

> data abstraction
> separation of the logical
> view of a data object
> (what is stored) from
> the physical view
> (how the information
> is stored)

### Data Abstraction

**Data abstraction** is another powerful tool we have seen for breaking down a large problem into manageable chunks. When we apply data abstraction to a complex problem, we initially specify the data objects involved and the operations to be performed on these data objects without being overly concerned with how the data objects will be represented and stored in memory. We can describe what information is stored in the data object without being specific as to how the information is organized and represented. This is the logical view of the data object as opposed to its physical view, the actual internal representation in memory. Once we understand the logical view, we can use the data object and its operators in our programs; however, we (or someone else) will eventually need to implement the data object and its operators before we can run any program that uses them. One simple example of data abstraction is our use of the C data type double, which is an abstraction for the set of real numbers. The computer hardware limits the range of real numbers that can be represented, and not all real numbers
