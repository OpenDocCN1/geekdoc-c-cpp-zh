![](bbox=[0.12, 0.09, 0.89, 0.26])

The size of an array can be calculated by multiplying the size of an individual element by the number of elements in the array. Table 7-1 shows the typical sizes of various arrays.

Table 7-1

| Array Definition | Number of Elements | Size of Each Element | Size of the Array |
| :--- | :--- | :--- | :--- |
| char letters[25]; | 25 | 1 byte | 25 bytes |
| short rings[100]; | 100 | 2 bytes | 200 bytes |
| int miles[84]; | 84 | 4 bytes | 336 bytes |
| float temp[12]; | 12 | 4 bytes | 48 bytes |
| double distance[1000]; | 1000 | 8 bytes | 8000 bytes |

# 7.2 Accessing Array Elements

CONCEPT: The individual elements of an array are assigned unique subscripts. These subscripts are used to access the elements.

Even though an entire array has only one name, the elements may be accessed and used as individual variables. This is possible because each element is assigned a number known as a subscript. A subscript is used as an index to pointin a specific element within an array. The first element is assigned the subscript 0, the second element is assigned 1, and so forth. The six elements in the array hours would have the subscripts 0 through 5. This is shown in Figure 7-4.

![](bbox=[0.12, 0.73, 0.89, 0.9])