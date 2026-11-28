which event-handler corresponds to which component? In other words, how can the compiler tell which button was pressed and activate the corresponding action?

The second problem is about the construction of the window: How can we create a new fully-functional window?

The first problem can be solved by using method equals. This is a method that all classes have and is used to compare the receiver object with the argument object for equivalence - x.equals(y) is true if both x and y reference the same object.

The code that follows shows how we can solve our first problem:

```
listenTo(close_button)
reactions += {
  case ButtonClicked(b2) =>
    if(b2.equals(close_button)) exit(0)
}
```

Having a solution for the first problem, let us see how we can solve the second problem.

When we say that a GUI application opens a new window, this means practically that the application will create an instance of class Frame. Since Frame is a super-class of MainFrame, creating an instance of Frame should be a procedure almost identical to the creation of a MainFrame. This is true and the only difference is that for any instance of MainFrame, "field" visible is always set to true, while this is not true for any instance of class Frame. If the value of this "field" is not true, then the window is not visible. Thus, we always need to give the proper value explicitly to this "field". Figure 6.7 shows what needs to be done in order to open a window when a button is pressed. In particular, we specify that a new instance of a particular class should be created when this button is pressed. The text is displayed in a TextArea, that is, a special component that can be used to display and/or input text. "Field" editable should be set to false so the user cannot edit the text contained in this component. "Field" text can be used to specify the contents of this component. Similarly, method append takes one string argument which is appended to the current contents of component. Finally, "fields" columns and rows can be used to set the number of rows and columns a text area may have.

The last problem we need to deal with is to find a way to close the new window when the user requests. Method dispose is the method we need to invoke in order to release all resources occupied by a particular window. The code in Figure 6.7 shows how we can assemble all these components to build our toy application. Although we have revealed many of the secrets of GUI programming in Scala, still we have not presented a real application. For this reason, in the next section we show how to build a (simple) desktop calculator in Scala.