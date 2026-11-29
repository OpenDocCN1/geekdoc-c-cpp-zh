# Rectangle

![](bbox=[0.056, 0.165, 0.26, 0.255])

# Move

![](bbox=[0.056, 0.295, 0.26, 0.385])

# Delete

![](bbox=[0.056, 0.425, 0.26, 0.515])

Figure 4. Some of Mondrian's domino icons

The domino is a visual representation of an example of the use of the command. The left and right sides of the icon are reduced-size before and after panels, a snapshot of the screen just before the command is executed, and a snapshot of the screen just after the command is executed. Using these before and after pictures to illustrate the built-in commands is a good way of encouraging the user to think about representing operations by their effect on concrete examples.

For example, the icon for the command that creates a new rectangle consists of a blank screen for the “before” picture, and a screen containing the newly created rectangle as the “after” picture. The icon for the delete command shows one of the visible rectangles selected in the “before” picture, and absent from the “after” picture.

The details of the screen snapshots can subtly indicate program state associated with the command. If the default drawing color is changed, the color of the new rectangle in the “after” part of the domino is changed to match. This provides feedback to the user that rectangles will now be drawn using the new default color.

Sometimes the screen snapshots are abstracted, not exact replicas of a screen state. Some aspects may be omitted, others emphasized, to better communicate the effect of the command. Examples of visual abstraction are enlarging the cursor to emphasize its position, or replacing the details of a bitmap image by its outline to indicate its size and position.

# An Example: Learning How To Draw An Arch

I will now present an example of how to extend Mondrian’s interface through programming by demonstration. Initially, the only graphical object creation primitive provided in the Mondrian editor creates colored rectangles. We can teach the system how to create a new kind of graphical object built out of sequences of graphical editor commands, providing, of course, that it can be made with the existing graphical vocabulary. The particular example I have chosen here is to teach the system how to draw an arch, in honor of Patrick Winston’s learning program that could be taught a generalized definition of an arch by presenting examples (albeit non-graphical examples).

The arch primitive will accept as its single argument a rectangle to serve as a template, in which the arch will be inscribed. To indicate this, an example of the