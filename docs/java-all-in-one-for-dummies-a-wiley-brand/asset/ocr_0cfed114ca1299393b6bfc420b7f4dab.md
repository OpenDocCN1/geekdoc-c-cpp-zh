To create a text area like the one shown in Figure 3-2, you must actually use two classes. First, you use the JTextArea class to create the text area. Unfortunately, text areas by themselves don’t have scroll bars, so you have to add the text area to a second component called a scroll pane, created by the JScrollPane class. Then you add the scroll pane — not the text area — to a panel so that it can be displayed.

Creating a text area isn’t as hard as it sounds. Here’s the code I used to create the text area shown in Figure 3-2, which I then added to a panel:

```
textNovel = new JTextArea(10, 25);
JScrollPane scroll = new JScrollPane(textNovel,
JScrollPane.VERTICAL_SCROLLBAR_ALWAYS,
JScrollPane.HORIZONTAL_SCROLLBAR_NEVER);
panel1.add(scroll);
```

Here the first statement creates a text area, giving it an initial size of 10 rows and 25 columns. Then the second statement creates a scroll pane. Notice that the text area object is passed as a parameter to the constructor for the JScrollPane, along with constants that indicate whether the scroll pane should include vertical or horizontal scroll bars (or both). Finally, the third statement adds the scroll pane to the panel named panel1.

The following sections describe the controllers and methods of the JTextArea and JScrollPane classes in more detail.

# The JTextArea class

Table 3-3 lists the most popular constructors and methods of the JTextArea class, which you use to create text areas. In most cases, you use the second constructor, which lets you set the number of rows and columns to display. The rows parameter governs the height of the text area, and the cols parameter sets the width.

| Constructor | Description |
| :--- | :--- |
| JTextArea() | Creates a new text area. |
| JTextArea(int rows, int cols) | Creates a new text area large enough to display the specified number of rows and columns. |
| JTextArea(String text, int rows, int cols) | Creates a new text area with the specified initial text value, large enough to display the specified number of rows and columns. |