+   7.1 Introduction
+   7.2 Arrays
+   7.3 Declaring and Creating Arrays
+   7.4 Examples Using Arrays
+   7.5 Case Study: Card Shuffling and Dealing Simulation
+   7.6 Enhanced for Statement
+   7.7 Passing Arrays to Methods
+   7.8 Case Study: Class GradeBook Using an Array to Store Grades
+   7.9 Multidimensional Arrays
+   7.10 Case Study: Class GradeBook Using a Two-Dimensional Array
+   7.11 Variable-Length Argument Lists
+   7.12 Using Command-Line Arguments
+   7.13 Class Arrays
+   7.14 Introduction to Collections and Class ArrayList
+   7.15 (Optional) GUI and Graphics Case Study: Drawing Arcs
+   7.16 Wrap-Up
+   Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises | Special Section: Building Your Own Computer | Making a Difference

# 7.1 Introduction

This chapter introduces data structures—collections of related data items. Arrays are data structures consisting of related data items of the same type. Arrays make it convenient to process related groups of values. Arrays remain the same length once they’re created, although an array variable may be reassigned such that it refers to a new array of a different length. We study data structures in depth in Chapters 20–22.

After discussing how arrays are declared, created and initialized, we present practical examples that demonstrate common array manipulations. We introduce Java’s exception-handling mechanism and use it to allow a program to continue executing when the program attempts to access an array element that does not exist. We also present a case study that examines how arrays can help simulate the shuffling and dealing of playing cards in a card-game application. We introduce Java’s enhanced for statement, which allows a program to access the data in an array more easily than does the counter-controlled for statement presented in Section 5.3. We enhance the GradeBook case study from Chapters 3–5. In particular, we use arrays to enable the class to maintain a set of grades in memory and analyze student grades from multiple exams. We show how to use variable-length argument lists to create methods that can be called with varying numbers of arguments, and we demonstrate how to process command-line arguments in method main. Next, we present some common array manipulations with static methods of class Arrays from the java.util package.

Although commonly used, arrays have limited capabilities. For instance, you must specify an array’s size, and if at execution time you wish to modify it, you must do so manually by creating a new array. At the end of this chapter, we introduce one of Java’s prebuilt data structures from the Java API’s collection classes. These offer greater capabilities than traditional arrays. They’re reusable, reliable, powerful and efficient. We focus on the ArrayList collection. ArrayLists are similar to arrays but provide additional functionality, such as dynamic resizing—they automatically increase their size at execution time to accommodate additional elements.