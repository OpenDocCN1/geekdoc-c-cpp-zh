+   - 11.3.3 At what time is the size of an array established? (p. 551)
+   - 11.3.4 How might we avoid processing empty positions in an array? (p. 551)

# 11.4 Two-Dimensional Arrays

Two-dimensional array A collection of components, all of the same type, structured in two dimensions. Each component is accessed by a pair of indexes that represent the component's position in each dimension.

A one-dimensional array is used to represent items in a list or sequence of values. In many problems, however, the relationships between data items are more complex than those implied by a simple list. A two-dimensional array is used to represent items in a table with rows and columns, provided that each item in the table is of the same data type. Two-dimensional arrays are useful for representing board games, such as chess, tic-tac-toe, or Scrabble, and in computer graphics, where the screen is thought of as a two-dimensional array.

A component in a two-dimensional array is accessed by specifying the row and column indexes of the item in the array. This is a familiar task. For example, if you want to find a street on a map, you look up the street name on the back of the map to find the coordinates of the street, usually a letter and a number. The letter specifies a column to look at, and the number specifies a row. You find the street where the row and the column meet.

FIGURE 11.9 shows a two-dimensional array with 100 rows and 9 columns. The rows are accessed by an integer ranging from 0 through 99; the columns are accessed by an integer ranging from 0 through 8. Each component is accessed by a row—column pair—for example, 0, 5.

![](bbox=[0.28, 0.62, 0.72, 0.93])

FIGURE 11.9 A Two-Dimensional Array