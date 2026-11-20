The usual way to create a scroll pane is to use the second constructor. You use the first parameter of this constructor to specify the component to which you want to add scroll bars. To add scroll bars to a textNovel text area, for example, you specify textNovel as the first parameter.

The second parameter tells the scroll pane whether to create a vertical scroll bar. The value you specify for this parameter should be one of the first three fields listed in Table 3-4:

+   - VERTICAL_SCROLLBAR_ALWAYS: Choose this field if you always want the scroll pane to show a vertical scroll bar.
+   - VERTICAL_SCROLLBAR_AS_NEEDED: Specify this field if you want to see the vertical scroll bar only when the text area contains more lines that can be displayed at once; the vertical scroll bar is shown only when it's needed.
+   - VERTICAL_SCROLLBAR_NEVER: Choose this field if you never want to see a vertical scroll bar onscreen.

The third parameter uses the three HORIZONTAL_SCROLLBAR constants to indicate whether the scroll pane includes a horizontal scroll bar always, never, or only when necessary.

Thus the following code adds scroll bars to a text area. The vertical scroll bar is always shown, but the horizontal scroll bar is shown only when needed:

```
JScrollPane scroll = new JScrollPane(textNovel,
JScrollPane.VERTICAL_SCROLLBAR_ALWAYS,
JScrollPane.HORIZONTAL_SCROLLBAR_AS_NEEDED);
```

Use the JScrollPane class with components other than text areas. As you see in Book VI, Chapter 4, scroll panes are often used with list controls as well.

# Using Check Boxes

A check box is a control that the user can click to check or clear. Check boxes usually let the user specify a Yes or No setting for an option. Figure 3-3 shows a frame with three check boxes.

![](bbox=[0.25, 0.79, 0.45, 0.89])

To create a check box, you use the JCheckBox class. Its favorite constructors and methods are shown in Table 3-5.