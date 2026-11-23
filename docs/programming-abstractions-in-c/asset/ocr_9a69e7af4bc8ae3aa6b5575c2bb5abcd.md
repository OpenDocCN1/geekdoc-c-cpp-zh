To make the idea of a cell a little easier to visualize, it often helps to start with a structure diagram before moving to an actual definition. In the editor buffer, a cell has two components: a character and link to the following cell. A single cell can therefore be diagrammed as follows:

![](bbox=[0.35, 0.2, 0.48, 0.24])

You can then represent a sequence of characters by linking several of these cells together. For example, the character sequence ABC could be represented as a linked list containing the following collection of cells:

![](bbox=[0.25, 0.32, 0.58, 0.37])

If the C is the last character in the sequence, you need to indicate that fact by putting a special value in the link field of that cell to indicate that there are no additional characters in the list. When programming in C++, it is customary to use the special pointer value NULL for this purpose. In list structure diagrams, however, it is common to indicate the NULL value with a diagonal line across the box, as shown in the preceding example.

To represent these cell structure diagrams in C++, you need to define a structure type to hold the data. The Cell structure must include a ch field for the character and a link field that points to the next cell. This definition is a bit unusual in that the Cell type is defined in terms of itself and is therefore a recursive type. The following type definition correctly represents the structure of a cell:

```
struct Cell {
 char ch;
 Cell *link;
 };
```

# Using a linked list to represent the buffer

You are now in a position to consider how you might use linked lists to represent the editor buffer. One possibility is to have the initial pointer in the linked list be the buffer, but this approach ignores the fact that you must also represent the cursor. The need to indicate a current buffer position suggests that the data members for the EditorBuffer class should consist of two pointers to Cell objects: a pointer called start that shows where the buffer starts and a pointer called cursor that indicates the current cursor position.