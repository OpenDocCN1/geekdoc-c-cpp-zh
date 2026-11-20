+   b) Initialize each of the six elements of one-dimensional integer array g to -1.
+   c) Find the maximum of the first one-hundred elements of floating-point array c.
+   d) Copy a hundred-element array a into a hundred-element array b, but in reverse order.
+   e) Compute the product of the third to the tenth elements, both inclusive, in a hundred-element integer array w.

# 7.9 Consider a two-by-three integer array t.

+   a) Write a statement that declares and creates t.
+   b) How many rows does t have?
+   c) How many columns does t have?
+   d) How many elements does t have?
+   e) Write access expressions for all the elements in row 1 of t.
+   f) Write access expressions for all the elements in column 2 of t.
+   g) Write a single statement that sets the element of t in row 0 and column 1 to zero.
+   h) Write individual statements to initialize each element of t to zero.
+   i) Write a nested for statement that initializes each element of t to zero.
+   j) Write a nested for statement that inputs the values for the elements of t from the user.
+   k) Write a series of statements that determines and displays the smallest value in t.
+   l) Write a single printf statement that displays the elements of the first row of t.
+   m) Write a statement that totals the elements of the third column of t. Do not use iteration.
+   n) Write a series of statements that displays the contents of t in tabular format. List the column indices as headings across the top, and list the row indices at the left of each row.

# 7.10 (Pixel Quantization) Use a one-dimensional array to solve the following problem:

You want to eventually perform some basic compression on an image. Assume that you will only be operating on a single row of the image, and that pixel colors are represented as simple numbers in the array. You are required to quantize the values of the pixels in the row. In other words, any pixel values appearing in a range will assume a value in that range as indicated below. This creates redundancy that can lead to better compression. Overwrite the original values in the array.

+   a) For 0–20: 10
+   b) For 21–40: 30
+   c) For 41–60: 50
+   d) For 61–80: 70
+   e) For 81–100: 90
+   f) For 101–120: 110
+   g) For 121–140: 130
+   h) For 141–160: 150
+   i) For 161–180: 170, and for all other pixel values, assumed a quantized value of 190
+   j) Print the array with the new, quantized values.

# 7.11 Write statements that perform the following one-dimensional-array operations:

+   a) Set elements of index 10–20, both inclusive, of integer array counts to zero.
+   b) Multiply each of the twenty elements of integer array bonus by 2.
+   c) Display the ten values of integer array bestScores, each on a new line.
+   d) Duplicate the ten values of integer array bestScores, each on a new line.

# 7.12 (Duplicate Elimination) Use a one-dimensional array to solve the following problem:

Write an application that inputs ten numbers, each between 10 and 100, both inclusive. Save each number that was read in an array that was initialized to a value of -1 for all elements. Assume a value of -1 indicates an array element is empty. You are then to process the array, and remove duplicate elements from the array containing the numbers you input. Display the contents of the array to demonstrate that the duplicate input values were actually removed. [Note: do not display array elements where the value is -1.]

# 7.13 Label the elements of a five-by-six two-dimensional array table to indicate the order in which they're set to zero by the following program segment: