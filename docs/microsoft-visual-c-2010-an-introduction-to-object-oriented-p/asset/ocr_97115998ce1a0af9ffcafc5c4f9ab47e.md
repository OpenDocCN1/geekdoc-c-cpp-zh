Storing values in variables provides programs with flexibility—a program that uses variables to replace constants can manipulate different values each time the program executes. When you add loops to your programs, the same variable can hold different values during successive cycles through the loop within the same program execution. This ability makes the program even more flexible. Learning to use the data structure known as an array offers further flexibility—you can store multiple values in adjacent memory locations and access them by varying a value that indicates which of the stored values to use. In this chapter, you will learn to create and manage C# arrays.

# Declaring an Array and Assigning Values to Array Elements

Sometimes, storing just one value in memory at a time is not adequate. For example, a sales manager who supervises 20 employees might want to determine whether each employee has produced sales above or below the average amount. When you enter the first employee’s sales figure into a program, you cannot determine whether it is above or below average because you will not know the average until you have entered all 20 figures. You might plan to assign 20 sales figures to 20 separate variables, each with a unique name, then sum and average them. That process is awkward and unwieldy, however—you need 20 prompts, 20 input statements using 20 separate storage locations (in other words, 20 separate variable names), and 20 addition statements. This method might work for 20 salespeople, but what if you have 30, 40, or 10,000 salespeople?

A superior approach is to assign the sales value to the same variable in 20 successive iterations through a loop that contains one prompt, one input statement, and one addition statement. Unfortunately, when you enter the sales value for the second employee, that data item replaces the figure for the first employee, and the first employee’s value is no longer available to compare to the average of all 20 values. With this approach, when the data-entry loop finishes, the only sales value left in memory is the last one entered.

The best solution to this problem is to create an array. An array is a list of data items that all have the same data type and the same name. Each object in an array is an array element. You can distinguish each element from the others in an array with a subscript (also called an index) is an integer contained within square brackets that indicates the position of one of an array’s elements.

You declare an array variable with a data type, a pair of square brackets, and an identifier. For example, to declare an array of double values to hold sales figures for salespeople, you write the following:

```
double[] sales;
```

In some programming languages, such as C++ and Java, you also can declare an array variable by placing the square brackets after the array name, as in double sales[];. This format is illegal in C#.