![](bbox=[0.313, 0.153, 0.75, 0.333])

Figure 7: Displaying the Change of the Background Color on Clicking a Button

Now, let's learn how labels and text fields are added to a frame window.

# ## Adding Labels and Text Fields

A label is a constant text, which is generally used to direct a user to do something. For example, in the form to create an e-mail address, you must have come across the text Name, in front of which you are provided blank space to enter your name. This Name text is known as the label and the blank space is known as a text field. The classes used to create a label and text field are `Label` and `TextField`, respectively. Table 8 lists the constructors of the `Label` class:

| Constructor | Description |
|---|---|
| `Label()` | Constructs an empty label. |
| `Label(String str)` | Constructs a label with the specified text. |
| `Label(String str, int alignment)` | Constructs a label with the specified string str, which is justified according to certain alignment constants, such as RIGHT, LEFT, or CENTER. Alignment constants are used with the class name, for example, `Label.Right`. |

Table 9 lists the noteworthy methods of the `Label` class:

| Method | Description |
|---|---|
| `String getText()` | Returns the text of a label. |
| `void setText(String str)` | Sets the specified string as the text of a label. |
| `void setAlignment(int Alignment)` | Sets a label to the specified alignment. |
| `int getAlignment()` | Returns the current alignment of a label. |