# How to work with jagged arrays

Figure 8-8 shows how to work with jagged arrays. Since the examples in this figure are similar to the examples for working with rectangular arrays shown in figure 8-6, you shouldn’t have much trouble understanding how they work. However, you should notice two differences in these examples.

First, two sets of brackets are used within the inner for loop to refer to each element in the array. Second, the inner loop uses the Length property to get the number of columns in each row. That makes sense if you remember that each row in a jagged array is an array. You must use the Length property because each row can have a different length. As a result, you can’t use the GetLength method to return the number of columns in a row as you do with rectangular arrays.