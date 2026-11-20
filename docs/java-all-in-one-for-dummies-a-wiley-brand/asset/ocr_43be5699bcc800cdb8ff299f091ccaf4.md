Figure 1-4 shows what this frame looks like when the program is run.

![](bbox=[0.15, 0.19, 0.48, 0.3])

# Creating Buttons

Next to labels, the Swing component you use most is the JButton component, which creates a button that the user can click. Figure 1-5 shows a frame with a single button.

![](bbox=[0.15, 0.485, 0.48, 0.61])

In Book VI, Chapter 2, you find out how to write the code that responds when the user clicks a button. Here I focus on how to create buttons and control their appearance. Table 1-4 lists the most commonly used constructors and methods that are for the JButton class.

| Constructor | Description |
|---|---|
| `JButton()` | Creates a new button with no initial text. |
| `JButton(String text)` | Creates a new button with the specified text. |
| Method | Description |
| `doClick()` | Triggers an action event for the button as though the user clicked it. (I tell you why this method is useful sometimes in Book VI, Chapter 2.) |