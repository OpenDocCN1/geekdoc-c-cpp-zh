+   - FlowLayout (p. 559) places components left to right in the order in which they’re added to the container. When the container’s edge is reached, components continue to display on the next line. FlowLayout allows GUI components to be left aligned, centered (the default) and right aligned.
+   - FlowLayout method setAlignment (p. 608) changes the alignment for a FlowLayout.
+   - BorderLayout (p. 592) the default for a JFrame arranges components into five regions: NORTH, SOUTH, EAST, WEST and CENTER. NORTH corresponds to the top of the container.
+   - A BorderLayout limits a Container to containing at most five components—one in each region.
+   - GridLayout (p. 611) divides a container into a grid of rows and columns.
+   - Container method validate (p. 613) recomputes a container’s layout based on the current layout manager for the Container and the current set of displayed GUI components.

# Section 14.19 Using Panels to Manage More Complex Layouts

Complex GUIs often consist of multiple panels with different layouts. Every JPanel may have components, including other panels, attached to it with Container method add.

# Section 14.20 JTextArea

+   - A JTextArea (p. 615) may contain multiple lines of text. JTextArea is a subclass of JTextComponent.
+   - Class Box (p. 617) is a subclass of Container that uses a BoxLayout layout manager (p. 617) to arrange the GUI components either horizontally or vertically.
+   - Box static method createHorizontalBox (p. 617) creates a box that arranges components from left to right in the order that they’re attached.
+   - Method getSelectedText (p. 617) returns the selected text from a JTextArea.
+   - You can set the horizontal and vertical scrollbar policies (p. 617) of a JScrollPane when it’s constructed. JScrollPane methods setHorizontalScrollBarPolicy (p. 618), and setVerticalScrollBarPolicy (p. 618) can be used to change the scrollbar policies at any time.

# Self-Review Exercises

# 14.1 Fill in the blanks in each of the following statements:

+   a) Method ______ is called when the mouse is moved with no buttons pressed and an event listener is registered to handle the event.
+   b) Text that cannot be modified by the user is called ______ text.
+   c) The ______ arranges GUI components in a Container.
+   d) To add a method for attaching GUI components is a method of class ______.
+   e) GUI is an acronym for ______.
+   f) Method ______ is used to specify the layout manager for a container.
+   g) A mouse-dragged method call is preceded by a(n) ______ method call and followed by a(n) ______ method call.
+   h) Class ______ contains methods that display message dialogs and input dialogs.
+   i) An input dialog capable of receiving input from the user is displayed with method ______ of class ______.
+   j) A dialog capable of displaying a message to the user is displayed with method ______ of class ______.
+   k) Both JTextFields and JTextAreas directly extend class ______.

# 14.2 Determine whether each statement is true or false. If false, explain why.

+   a) BorderLayout is the default layout manager for a JFrame’s content pane.
+   b) When the mouse cursor is moved into the bounds of a GUI component, method mouseOver is called.
+   c) A JPanel cannot be added to another JPanel.