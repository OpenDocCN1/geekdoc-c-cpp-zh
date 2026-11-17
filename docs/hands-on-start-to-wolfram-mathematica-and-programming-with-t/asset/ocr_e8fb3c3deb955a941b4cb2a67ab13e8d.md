Column does not use Spacer because Spacer is only used for creating horizontal space. You might be thinking, well, can Row just take a number for determining spacing between elements? The reason it does not is because you might want to separate the elements of a row with something other than a space, like a symbol, as follows: Row[{"a", "b", "c"}, A]. This command will return output as a / b / c, but that would not be possible if only blank space were allowed to be placed between row elements.

The Grid command can be used to create two-dimensional layouts. Grid takes a list of lists as its argument: the first sublist becomes the first row of the grid, the second sublist becomes the second row of the grid and so on. Then, the position of the elements within each sublist determines in which column the element is displayed. This is most easily seen with a simple example.

```
Grid[{
 {a, b, c},
 {d, e, f},
 {g, h, i}
 }]

a b c
d e f
g h i
```

The first list, {a, b, c}, becomes the first row, with a in the first column, b in the second column and c in the third column.

Grid has many options available for changing things like the alignment of elements, whether a frame is drawn around the grid and whether dividers are placed between individual elements. The following command creates a grid where the content is aligned to the left, a frame is drawn around the entire grid and dividers are placed between each element of the grid.