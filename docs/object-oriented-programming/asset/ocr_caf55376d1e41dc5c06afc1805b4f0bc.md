# Listing 21: Using the for-each Loop

```
class ForEachDemo
{
public static void main(String args[])
{
int arr[]={1,3,5,7,9,11,13,15,17,19}; //declare an array with 10 elements
System.out.println("First 10 odd numbers are as follows:");
for(int i:arr) // use each to retrieve elements from an array
{
System.out.println(i); // i represents each element of array
}
}
}
```

In Listing 21, the for-each loop is used to display each element of an array. Here, there is a collection of array type containing ten elements. The for-each loop will execute 10 times and i will represent these elements thereby executing statements for each of these elements, as shown in Figure 21:

![](bbox=[0.34, 0.405, 0.725, 0.55])

# Figure 21: Showing the Output of the ForEachDemo Program

In Figure 21, the numbers in the array are displayed using the for-each loop. Apart from using single loops in your program, you can also use nested loops in you program. Let's discuss nested loops in the following section.

# Working with Nested Loop

It is possible to nest conditional statements as well as iteration statements in Java. Nested statements can be conditional statements within another conditional statements (nested if statements) or it can also be iteration statements containing other iteration statements (nested for loop, while loop, of do-while loop).

A nested for loop is the for loop within another for loop. Here, execution starts from the outer for loop and the control then passes to the inner for loop. The inner for loop continues to execute till the inner loop condition evaluates to true. Once the inner loop is completed, the flow of execution is passed to outer loop for the next iteration and executes till the evaluation returns true. Let's understand the use of nested for loop with the help of the NestedLoopDemo.java file shown in Listing 22 (you can find the NestedLoopDemo.java file on the CD in the code\chapter 4 folder):