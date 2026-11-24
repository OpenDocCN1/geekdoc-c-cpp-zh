
Now let us move on to the function for building a regular polygon. We let the user specify the position of the upper-left corner of a bounding square, and the desired radius.

The vertices computed using the equations from Step 1 assume the polygon is centered at the origin. To draw a polygon within the bounding square positioned with its upper-left corner at (x, y), the vertices will have to be offset by

```
xOffset = x + radius
yOffset = y + radius
```

Now, the vertices can be computed and saved in a list.

The function for this task is shown below. Note that as each coordinate is computed, it must be converted to an integer using the round function. In addition, the trigonometric functions require the angle be specified in radians. We use the radians function to convert from degrees to radians. This function, as well as sin and cos, are defined in the math module.

```
## Computes and builds a list of vertices for a regular convex polygon as
## defined within a bounding square.
## @param x the x-coordinate of the upper-left corner of the bounding square
## @param y the y-coordinate of the upper-left corner of the bounding square
## @param sides the number of sides for the polygon
## @param radius the radius of regular polygon
## @return the list of vertices stored in the format [[x1, y1], ... [xn, yn]]
##
def buildRegularPolygon(x, y, sides, radius) :
    xOffset = x + radius
    yOffset = y + radius
    angle = 0.0
    angleInc = radians(360 / sides)
    vertexList = [ ]
    for i in range(sides) :
        xVertex = xOffset + radius * cos(angle)
        yVertex = yOffset + radius * sin(angle)
        vertexList.append([round(xVertex), round(yVertex)])
        angle = angle + angleInc
    return vertexList
```

Step 5 Put all of the functions together in a single Python source file.

See ch06/drawPoly.py in your source code for the complete program.

## Use lists for collecting values.

- A list is a container that stores a sequence of values.
- Each individual element in a list is accessed by an integer index i, using the notation list[i].
- A list index must be at least zero and less than the number of elements in the list.
- An out-of-range error, which occurs if you supply an invalid list index, can cause your program to terminate.
- You can iterate over the index values or the elements of a list.
- A list reference specifies the location of a list. Copying the reference yields a second reference to the same list.

![](img/750b92790cdabe8df976962ba8bc905d_348_0.png)

## Know and use the built-in operations for lists.

![](img/750b92790cdabe8df976962ba8bc905d_349_0.png)

- Use the insert method to insert a new element at any position in a list.
- The `in` operator tests whether an element is contained in a list.
- Use the `pop` method to remove an element from any position in a list.
- Use the `remove` method to remove an element from a list by value.
- Two lists can be concatenated using the plus (+) operator.
- Use the `list()` function to copy the elements of one list into a new list.
- Use the slice operator (:) to extract a sublist or substrings.

![](img/750b92790cdabe8df976962ba8bc905d_349_1.png)

## Know and use common list algorithms.

- When separating elements, don't place a separator before the first element.
- A linear search inspects elements in sequence until a match is found.
- Use a temporary variable when swapping two elements.

## Implement functions that process lists.

- Lists can occur as function arguments and return values.
- When calling a function with a list argument, the function receives a list reference, not a copy of the list.
- A tuple is created as a comma-separated sequence enclosed in parentheses.

## Combine and adapt algorithms for solving a programming problem.

- By combining fundamental operations and algorithms, you can solve complex programming tasks.
- You should be familiar with the implementation of fundamental algorithms so that you can adapt them.

## Discover algorithms by manipulating physical objects.

![](img/750b92790cdabe8df976962ba8bc905d_349_2.png)

- Use a sequence of coins, playing cards, or toys to visualize a list of values.
- You can use paper clips as position markers or counters.

## Use tables for data that is arranged in rows and columns.

- Individual elements in a table are accessed by using two index values, `table[i][j]`.

![](img/750b92790cdabe8df976962ba8bc905d_349_3.png)

## REVIEW QUESTIONS

### R6.1 Given the list values = [ ], write code that fills the list with each set of numbers below.
a. 1 2 3 4 5 6 7 8 9 10
b. 0 2 4 6 8 10 12 14 16 18 20
c. 1 4 9 16 25 36 49 64 81 100
d. 0 0 0 0 0 0 0 0 0 0
e. 1 4 9 16 9 7 4 9 11
f. 0 1 0 1 0 1 0 1 0 1
g. 0 1 2 3 4 0 1 2 3 4

### R6.2 Consider the following list:

a = [1, 2, 3, 4, 5, 4, 3, 2, 1, 0]

What is the value of total after each of the following loops complete?

a. total = 0
   for i in range(10) :
       total = total + a[i]
   
b. total = 0
   for i in range(0, 10, 2) :
       total = total + a[i]
   
c. total = 0
   for i in range(1, 10, 2) :
       total = total + a[i]
   
d. total = 0
   for i in range(2, 11) :
       total = total + a[i]
   
e. total = 0
   i = 1
   while i < 10 :
       total = total + a[i]
       i = 2 * i
   
f. total = 0
   for i in range(9, -1, -1) :
       total = total + a[i]
   
g. total = 0
   for i in range(9, -1, -2) :
       total = total + a[i]
   
h. total = 0
   for i in range(0, 10) :
       total = a[i] - total

### R6.3 Describe three different ways of making a copy of a list that don't involve the list() function.

### R6.4 Consider the following list:

a = [1, 2, 3, 4, 5, 4, 3, 2, 1, 0]

What are the contents of the list after each of the following loops complete? (For each part, assume the list contains the original list of values.)

a. for i in range(1, 10) :
       a[i] = a[i - 1]
   
b. for i in range(9, 0, -1) :
       a[i] = a[i - 1]
   
c. for i in range(9) :
       a[i] = a[i + 1]
   
d. for i in range(8, -1, -1) :
       a[i] = a[i + 1]

e. for i in range(1, 10) :
   a[i] = a[i] + a[i - 1]

f. for i in range(1, 10, 2) :
   a[i] = 0

g. for i in range(5) :
   a[i + 5] = a[i]

h. for i in range(1, 5) :
   a[i] = a[9 - i]

### R6.5 Write a loop that fills a list values with ten random numbers between 1 and 100. Write code for two nested loops that fill values with ten different random numbers between 1 and 100.

### R6.6 Write Python code for a loop that simultaneously computes both the maximum and minimum of a list.

### R6.7 What is wrong with each of the following code segments?
a. values = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
   for i in range(1, 11) :
       values[i] = i + 1
b. values = []
   for i in range(len(values)) :
       values[i] = i + 1

### R6.8 Write for loops that iterate over the elements of a list without the use of the range function for the following tasks.
a. Printing all elements of a list in a single row, separated by spaces.
b. Computing the product of all elements in a list.
c. Counting how many elements in a list are negative.

### R6.9 What is an index of a list? What are the legal index values? What is a bounds error?

### R6.10 Write a program that contains a bounds error. Run the program. What happens on your computer?

### R6.11 Write a loop that reads ten numbers and a second loop that displays them in the opposite order from which they were entered.

### R6.12 For the operations on lists below, provide the header and function comment for a function. Do not implement the functions.
a. Sort the elements in decreasing order.
b. Print all elements, separated by a given string.
c. Count how many elements are less than a given value.
d. Remove all elements that are less than a given value.
e. Place all elements that are less than a given value in another list.

### R6.13 Trace the flow of the loop in Section 6.3.3 with the given example. Show two columns, one with the value of i and one with the output.

### R6.14 Trace the flow of the loop in Section 6.3.5, where values contains the elements 80 90 100 120 110. Show two columns for pos and found. Repeat the trace when values contains the elements 80 90 120 70.
