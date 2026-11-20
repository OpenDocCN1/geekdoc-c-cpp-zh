# **TRY IT OUT 17-5**

Donald wants to review the performance of his four stores by comparing the total sales of each store. Write a subroutine, RowSum(), that calculates and displays the sum for each row of the sales matrix.

# # Arrays of Three or More Dimensions

You've learned that using 2D arrays is a convenient way to represent a table or a matrix. Small Basic also supports arrays with more than two dimensions. You can use the syntax for creating 2D arrays to create arrays with even higher dimensions. Let's explore how to create three-dimensional (3D) arrays in Small Basic.

Let's work with a shelf that has five racks. Each rack has three rows and four columns, and each position in the shelf has a box that contains screws of a certain size. Look at Figure 17-7 and imagine boxes of different screw sizes in each column and row (that's 12 boxes). Then imagine that same number of boxes on all five racks. That's 60 boxes in total!

![](bbox=[0.23, 0.43, 0.9, 0.74])

Figure 17-7: Visualizing a 3D array

We'll examine a program that fills each box with a random number that indicates the size of the screws in that box. The program is shown in Listing 17-7:

```
1 ' 3DArrayDemo.sb
2
3 For rack = 1 to 5 ' For each rack
4 For row = 1 to 3 ' For each row
```