# # How to work with rectangular arrays

So far, this chapter has shown how to use an array that uses one index to store elements in a one-dimensional array. Now, you’ll learn how to work with rectangular arrays that use two indexes. You can think of a rectangular array as a table that has rows and columns. Since rectangular arrays store data in two dimensions, they’re also known as two-dimensional arrays.

Although it’s possible to create arrays that contain more than two dimensions, that’s rarely necessary. However, if you do need to use an array that has three or more dimensions, you can extend the two-dimensional techniques that you’ll learn next.

# # How to create a rectangular array

Figure 8-5 shows how to create a rectangular array. To do that, you code the number of dimensions within the angle brackets following the data type. For a rectangular array, for example, you code the number 2. Then, when you use the gnew keyword to create an array, you specify the number of rows in the array, followed by the number of columns in the array within the parentheses.

The first statement in this figure creates a rectangular array of integers. In this case, the array has three rows and two columns. After this statement executes, each element in the array will be assigned the default value of 0 as described in figure 8-1.

# # How to assign values to a rectangular array

After you create an array, you can assign values to it. To do that, you refer to each element of the array using its row and column index. This is illustrated by the table of index values shown in figure 8-5. Because this array consists of four rows and four columns, the index values range from 0,0 to 3,3.

To assign values to the elements of a rectangular array, you can code one statement for each element as shown in the first example. These statements assign values to the elements of the numbers array that was created by the first statement in this figure.

You can also assign values to a rectangular array when you declare it as illustrated by the second and third examples. Here, the second example creates the numbers array and assigns values to it by coding three sets of braces within an outer set of braces. The three sets of inner braces represent the three rows in the array, and the values in these braces are assigned to the two columns in each row. The third example works the same except that it uses string objects instead of int values.