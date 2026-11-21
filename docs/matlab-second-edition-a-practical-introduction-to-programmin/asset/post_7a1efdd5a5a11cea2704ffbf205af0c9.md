
concepts will be explained carefully and systematically. Very basic concepts, such as looping to calculate a sum, counting in a conditional loop, and error-checking, are not found in many texts but will be covered here.

## File Input/Output

Many applications in engineering and the sciences involve manipulating large data sets that are stored in external files. Most MATLAB texts at least mention the save and load functions, and in some cases selected lower-level file input/output functions as well. Since file input and output is so fundamental to so many applications, this book will cover several low-level file input/output functions, as well as reading from and writing to spreadsheet files. Later chapters will also deal with audio and image files. These file input/output concepts are introduced gradually: first load and save in Chapter 2, then lower-level functions in Chapter 9, and finally sound and images in Chapter 14.

## User-Defined Functions

User-defined functions are a very important programming concept, and yet many times the nuances and differences among concepts such as types of functions and function calls versus function headers can be very confusing to beginning programmers. Therefore, these concepts are introduced gradually. First, functions that calculate and return one single value—arguably the easiest type of functions to understand—are demonstrated in Chapter 2. Later, functions that return no values and functions that return multiple values are introduced in Chapter 6. Finally, advanced function features are shown in Chapter 10.

## Advanced Programming Concepts

In addition to the basics, some advanced programming concepts, such as string manipulation, data structures (e.g., structures and cell arrays), recursion, anonymous functions, and variable number of arguments to functions, are covered. Sorting, searching, and indexing are also addressed. All of these are again approached systematically; for example, cell arrays are covered before they are used in file input functions and as labels on pie charts.

## Problem-Solving Tools

In addition to the programming concepts, some basic mathematics necessary for solving many problems will be introduced. These will include statistical functions, solving sets of linear algebraic equations, and fitting curves to data. The use of complex numbers and some calculus (integration and differentiation) will also be introduced. The basic math will be explained and the built-in functions in MATLAB to perform these tasks will be described.

## Plots, Imaging, and Graphical User Interfaces

Simple two-dimensional plots are introduced very early in the book in Chapter 2 so that plot examples can be used throughout. Chapter 11 then shows more plot types, and demonstrates customizing plots and how the graphics properties are handled in MATLAB. This chapter makes use of strings and cell arrays to customize labels. Also, there is an introduction to image processing and the basics necessary to understand programming graphical user interfaces (GUIs) in Chapter 14.

## Vectorized Code

Efficient uses of the capabilities of the built-in operators and functions in MATLAB are demonstrated throughout the book. However, to emphasize the importance of using MATLAB efficiently, vectorized code is treated in a separate chapter. Techniques, such as preallocating vectors and using logical vectors, are featured, as well as methods of determining how efficient the code is.

## Layout of Text

The book consists of two parts. The first part covers programming constructs and demonstrates the programming method versus efficient use of built-in functions to solve problems. The second part covers tools that are used for basic problem solving, including plotting, image processing, and mathematical techniques to solve systems of linear algebraic equations, fit curves to data, and perform basic statistical analyses. The first six chapters cover the very basics in MATLAB and in programming, and are all prerequisites for the rest of the book. After that, many chapters in the problem-solving section can be introduced when desired, to produce a customized flow of topics in the book. This is true to an extent, although the order of the chapters has been chosen carefully to ensure that the coverage is systematic.

The individual chapters are described here, as well as which topics are required for each chapter. Part I, Introduction to Programming Using MATLAB, includes the following chapters.

### Chapter 1: Introduction to MATLAB

covers expressions, operators, characters, variables, and assignment statements. Scalars, vectors, and matrices are all introduced as are many built-in functions that manipulate them.

### Chapter 2: Introduction to MATLAB Programming

introduces the idea of algorithms and scripts. This includes simple input and output, and comments. Scripts are then used to create and customize simple plots, and to do file input and output. Finally, the concept of a user-defined function is introduced with only the type of function that calculates and returns a single value.

### Chapter 3: Selection Statements

introduces relational expressions and their use in if statements, with else and elseif clauses. The switch statement is also demonstrated, as is the concept of choosing from a menu. Also, functions that return logical true or false are introduced.

### Chapter 4: Loop Statements

introduces the concepts of counted (for) and conditional loops (while). Many common uses, such as summing and counting, are covered. Nested loops are also introduced. Some more sophisticated uses of loops, such as error-checking and combining loops and selection statements, are also covered.

### Chapter 5: Vectorized Code

introduces the idea of “vectorizing” code, which essentially means rewriting code that uses loops to more efficiently make use of built-in functions, and the fact that operations can be done on vectors and matrices in MATLAB. Functions that are useful in vectorizing code are emphasized in this chapter. Functions that time the speed of code are also introduced.

Knowledge of the concepts presented in the first five chapters is assumed throughout the rest of the book.

### Chapter 6: MATLAB Programs

covers more on scripts and user-defined functions. User-defined functions that return more than one value and also that do not return anything are introduced. The concept of a program in MATLAB, which consists of a script that calls user-defined functions, is demonstrated with examples. A longer menu-driven program is shown as a reference, but could be omitted. Subfunctions and scope of variables are also introduced, as are some debugging techniques.

This program concept is used throughout the rest of the book.

### Chapter 7: String Manipulation

covers many built-in string manipulation functions as well as converting between string and number types. Several examples include using custom strings in plot labels and input prompts.

### Chapter 8: Data Structures: Cell Arrays and Structures

introduces two main data structures: cell arrays and structures. Once structures are covered, more complicated data structures, such as nested structures and vectors of structures, are also introduced. Cell arrays are used in several applications in later chapters, such as file input in Chapter 9, variable number of function arguments in Chapter 10, and plot labels in Chapter 11, and are therefore considered important and are covered first. The rest of the chapter on structures can be omitted.

### Chapter 9: Advanced File Input and Output

covers lower-level file input/output statements that require opening and closing the file. Functions that can read the entire file at once as well as those that require reading one line at a time are introduced, and examples that demonstrate the differences in their use are shown. Additionally, reading from and writing to spreadsheet files and also .mat files that store MATLAB variables are introduced. Cell arrays and string functions are used extensively in this chapter.

### Chapter 10: Advanced Functions

covers more advanced features of and types of functions such as anonymous functions, nested functions, and recursive functions. Function handles and their use both with anonymous functions and function functions are introduced. The concept of having a variable number of input and/or output arguments to a function is introduced; this is implemented using cell arrays. String functions are also used in several examples in this chapter. The section on recursive functions is at the end and may be omitted.

Part II, Advanced Topics for Problem Solving with MATLAB, contains the following chapters.

### Chapter 11: Advanced Plotting Techniques

continues with more on the plot functions introduced in Chapter 2. Various two-dimensional plot types, such as pie charts and histograms, are introduced, as is customizing plots using cell arrays and string functions. Three-dimensional plot functions as well as selected functions that create the coordinates for specified objects are demonstrated. The notion of Handle Graphics® is covered, and selected graphics properties, such as line width and color, are introduced. Applications that involve reading data from files and then plotting using both cell arrays and string functions.

### Chapter 12: Matrix Representation of Linear Algebraic Equations

introduces a basic method that can be used in MATLAB to solve systems of equations using a matrix representation. First, matrix and vector operations and matrix definitions are described. This section can be covered at any point after Chapter 5. Then, matrix solutions using the Gauss-Jordan and Gauss-Jordan elimination methods are described. This section includes mathematical techniques and also the MATLAB functions that implement them.

### Chapter 13: Basic Statistics, Sets, Sorting, and Indexing

starts with some of the built-in statistical and set operations in MATLAB. Since some of these require a sorted data set, methods of sorting are described. Finally, the concepts of indexing into a vector and searching a vector are introduced. Sorting a vector of structures and indexing into a vector of structures are described, but these sections can be omitted. A recursive binary search function is in the end and may be omitted.

### Chapter 14: Sights and Sounds

briefly discusses sound files and introduces image processing. An introduction to programming graphical user interfaces is also given, including the creation of a button group. Nested functions are used in the GUI examples. A patch function example uses a structure.

### Chapter 15: Advanced Mathematics

covers three basic topics: curve fitting, complex numbers, and integration and differentiation in calculus. Finally,
