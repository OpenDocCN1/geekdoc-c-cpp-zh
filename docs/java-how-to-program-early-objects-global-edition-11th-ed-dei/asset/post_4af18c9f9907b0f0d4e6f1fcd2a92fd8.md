
## Arrays and ArrayLists

![](img/4280821619cd5e3c795c4b5e26f298e0_309_0.png)

### Objectives

In this chapter you'll:

- Learn what arrays are.
- Use arrays to store data in and retrieve data from lists and tables of values.
- Declare arrays, initialize arrays and refer to individual elements of arrays.
- Iterate through arrays with the enhanced for statement.
- Pass arrays to methods.
- Declare and manipulate multidimensional arrays.
- Use variable-length argument lists.
- Read command-line arguments into a program.
- Build an object-oriented instructor gradebook class.
- Perform common array manipulations with the methods of class Arrays.
- Use class ArrayList to manipulate a dynamically resizable array-like data structure.

- 7.1 Introduction
- 7.2 Arrays
- 7.3 Declaring and Creating Arrays
- 7.4 Examples Using Arrays
- 7.4.1 Creating and Initializing an Array
- 7.4.2 Using an Array Initializer
- 7.4.3 Calculating the Values to Store in an Array
- 7.4.4 Summing the Elements of an Array
- 7.4.5 Using Bar Charts to Display Array Data Graphically
- 7.4.6 Using the Elements of an Array as Counters
- 7.4.7 Using Arrays to Analyze Survey Results
- 7.5 Exception Handling: Processing the Incorrect Response
- 7.5.1 The try Statement
- 7.5.2 Using the catch Block
- 7.5.3 Specifying the Method of the Exception Parameter
- 7.6 Case Study: Card Shuffling and Dealing Simulation
- 7.7 Enhanced for Statement
- 7.8 Passing Arrays to Methods
- 7.9 Pass-By-Value vs. Pass-By-Reference
- 7.10 Case Study: Class GradeBook Using an Array to Store Grades
- 7.11 Multidimensional Arrays
- 7.11.1 Arrays of One-Dimensional Arrays
- 7.11.2 Two-Dimensional Arrays with Rows of Different Lengths
- 7.11.3 Initializing Two-Dimensional Arrays
- 7.11.4 Two-Dimensional Array Example: Displaying Element Values
- 7.11.5 Common Multidimensional-Array Manipulations Performed with for Statements
- 7.12 Case Study: Class GradeBook Using a Two-Dimensional Array
- 7.13 Variable-Length Argument Lists
- 7.14 Using Command-Line Arguments
- 7.15 Class Arrays
- 7.16 Introduction to Collections and Class ArrayList
- 7.17 (Optional) GUI and Graphics Case Study: Drawing Arcs
- 7.18 Wrap-Up

Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises | Special Section: Building Your Own Computer | Making a Difference

## 7.1 Introduction

This chapter introduces data structures—collections of related data items. Array objects are data structures consisting of related data items of the same type. Arrays make it convenient to process related groups of values. Arrays remain the same length once they’re created. We study data structures in depth in Chapters 16–21.

After discussing how arrays are declared, created and initialized, we present practical examples that demonstrate common array manipulations. We introduce Java’s exception-handling mechanism and use it to allow a program to continue executing when it attempts to access an array element that does not exist. We also present a case study that examines how arrays can help simulate the shuffling and dealing of playing cards in a card-game application. We introduce Java’s enhanced for statement, which allows a program to access the data in an array more easily than does the counter-controlled statement presented in Section 5.3. We build two versions of an instructor GradeBook case study that uses arrays to maintain sets of student grades in memory and analyze student grades. We show how to use variable-length argument lists to create methods that can be called with varying numbers of arguments, and we demonstrate how to process command-line arguments in method main. Next, we present some common array manipulations with static methods of class Arrays from the java.util package.

Although commonly used, arrays have limited capabilities. For example, you must specify an array’s size, and if at execution time you wish to modify it, you must do so by creating a new array. At the end of this chapter, we introduce one of Java’s prebuilt data structures from the Java API’s collection classes. These offer greater capabilities than traditional arrays. They’re reusable, reliable, powerful and efficient. We focus on the ArrayList collection. ArrayLists are similar to arrays but provide additional functionality, such as dynamic resizing as necessary to accommodate more or fewer elements.

**Java SE 8** After reading Chapter 17, Lambdas and Streams, you’ll be able to reimplement many of Chapter 7’s examples in a more concise and elegant manner, and in a way that makes them easier to parallelize to improve performance on today’s multi-core systems.

Recall from the Preface that Chapter 17 is keyed to many earlier sections of the book so that you can conveniently cover lambdas and streams if you’d like. If so, we recommend that after you complete Chapter 7, you read Sections 17.1–17.7, which introduce the lambdas and streams concepts and use them to rework examples from Chapters 4–7.

## 7.2 Arrays

An array is a group of variables (called elements or components) containing values that all have the same type. Arrays are objects, so they’re considered reference types. As you’ll soon see, what we typically think of as an array is actually a reference to an array object in memory. The elements of an array can be either primitive types or reference types (including arrays, as we’ll see in Section 7.11). To refer to a particular element in an array, specify the name of the reference to the array and the position number of the element in the array. The position number of the element is called the element’s index or subscript.

### *Logical Array Representation*

Figure 7.1 shows a logical representation of an integer array called c. This array contains 12 elements. A program refers to any one of these elements with an array-access expression that includes the name of the array followed by the index of the particular element in square brackets ([]). The first element in every array has index zero and is sometimes called the zeroth element. Thus, the elements of array c are c[0], c[1], c[2] and so on. The highest index in array c is 11, which is 1 less than 12—the number of elements in the array. Array names follow the same conventions as other variable names.

An index must be a nonnegative integer that’s less than the array’s size. A program can use an expression as an index. For example, if we assume that variable a is 5 and variable b is 6, then the statement

```
c[a + b] += 2;
```

adds 2 to array element c[11]. An indexed array name is an array-access expression, which can be used on the left side of an assignment to place a new value into an array element.

> **Common Programming Error 7.1**
> An index must be an int value or a value of a type that can be promoted to int—namely, byte, short or char, but not long; otherwise, a compilation error occurs.

![](img/4280821619cd5e3c795c4b5e26f298e0_312_0.png)

Fig. 7.1 | A 12-element array.

Let's examine array c in Fig. 7.1 more closely. The name of the array is c. Every array object knows its own length and stores it in a length instance variable. The expression c.length returns array c's length. Even though a length instance variable of an array is public, it cannot be changed because it's a final variable. This array's 12 elements are referred to as c[0], c[1], c[2], ..., c[11]. The value of c[0] is -45, the value of c[1] is 6, the value of c[2] is 0, the value of c[7] is 62 and the value of c[11] is 78. To calculate the sum of the values contained in the first three elements of array c and store the result in variable sum, we would write

```
sum = c[0] + c[1] + c[2];
```

To divide the value of c[6] by 2 and assign the result to the variable x, we would write

```
x = c[6] / 2;
```

## 7.3 Declaring and Creating Arrays

Array objects occupy space in memory. Like other objects, arrays are created with keyword new. To create an array object, you specify the type of the array elements and the number of elements as part of an array-creation expression that uses keyword new. Such an expression returns a reference that can be stored in an array variable. The following declaration and array-creation expression create an array object containing 12 int elements and store the array's reference in the array variable named c:

```
int[] c = new int[12];
```

This expression can be used to create the array in Fig. 7.1. When an array is created, each of its elements receives a default value—zero for the numeric primitive-type elements, false for boolean elements and null for references. As you'll soon see, you can provide nondefault element values when you create an array.
