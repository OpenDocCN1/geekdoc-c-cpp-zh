
Contributed by Richard Potter
See Chapter 17, Triggers; see also analyses in this Appendix

## Realistic base functionality

### MacDraw II running on a Macintosh

The functionality most likely to be of use is:

- create rounded rectangle given upper-left vertex and lower-right vertex
- select object
- move selected object back one position
- move handle of selected object

## Task description

MacDraw II can create text fields and it can create rounded rectangles, but there is no way to have the size and location of the rounded rectangle automatically adjust to the size and location of the text field.

The task is to create a rounded rectangle that is slightly larger than a given text field and place it so that it wraps around the text field.

## Interesting aspects

A fellow lab member discovered that this task was tedious to do manually when he was mocking up a user interface design with MacDraw II and decided to represent buttons with text fields wrapped in rounded rectangles.

![](img/51caaf34f55bf35295cd6b52b928f8ff_603_0.png)

## MatchTool 2 automates Wrap in rounded rectangle

### Search

![](img/51caaf34f55bf35295cd6b52b928f8ff_604_0.png)

### Replace

![](img/51caaf34f55bf35295cd6b52b928f8ff_604_1.png)

The contents of the search and replace panes are shown. To make the figure less cluttered, only the constraints relating to the top right vertices of the text and rectangle are displayed. Symmetric constraints are present on the other vertices, yielding a total of 12 constraints.

Analyzed by David Kurlander
Task by Richard Potter
See Chapters 12, Chimera; and 15, Macros by example; and [Kurlander 92b];
the task is described in this Appendix

## Demonstration scenario

To perform this task, we make use of MatchTool 2, described briefly in Chapter 12 and more extensively in [Kurlander 92b]. In the search pane we type any text, and check only the object class property in the search column so that any text string in the scene is considered a valid match.

Next we copy the text in the search pane to the replace pane, and place a rounded rectangle around it. When the rectangle is first added to the scene, it appears above the text, so we execute a command to change the overlap order.

Next we add geometric constraints to both objects in the replace pane to precisely adjust the geometry of the rectangle in relation to the text. Since the text should not move when we add subsequent constraints to it, we place fixed location constraints on all of the text's vertices (often called handles). Next we add distance constraints between each vertex of the rectangle and the corresponding vertex of the text. Finally we add angle constraints between each vertex of the rectangle and any two vertices of the text. For example, we create a 135 degree angle constraint between the two top right vertex of the rectangle, the top right vertex of the text, and the text's top left vertex.

This collection of constraints completely specifies the desired margin and orientation between the text and the new rectangle. We check constraints in the replace column, so that MatchTool 2 alters only constrained geometry during the replacement and adds new objects constrained to existing objects (in this case the rectangle is added).

The search and replace pattern is now defined to match on any text and place a rounded rectangle around it. Several other different, but semantically equivalent, sets of constraints could have been chosen instead. The user can invoke this newly defined replacement everywhere in the scene, or at a particular location. This rule can be saved in an archive for future use.

## Contributions by the scenario components

Various components of the scenario contribute to automating this task:

- Base functionality of the application (Chimera)
  - commands to create text and rectangle
  - commands to create the search and replace examples (can be drawn within the editor panels of the MatchTool or copied from another scene)
  - component to add and solve constraints (this could be provided by the PBD system, but is in Chimera because it is useful during ordinary editing)

- Base functionality of the PBD system
  - searches for objects matching a set of graphical or geometric properties
  - replaces a specified set of properties with new values

- Contribution of the user
  - draws or copies sample search and replace objects, possibly with constraints
  - declares which properties of these objects are significant
  - sets search and replace parameters to control details of the matching and substitution process
  - specifies the location for the search

- Communication between the PBD system and the application
  - during search and replace, MatchTool 2 reads the display list of three graphical editors: the search pane, the replace pane, and the main editor
  - during the replace, MatchTool 2 invokes editor methods to change the properties of objects in the main editor scene, add new objects, and delete existing ones; it can also invoke editor methods to add or delete constraints, and solve the constraint system

- User interface features of the PBD system required for instructing the task
  - two graphical editor panes to contain search and replace example objects
  - two columns of checkboxes to specify which properties of the search and replace objects are significant
  - various other widgets to set search and replace parameters

## Lessons learned

In contrast to using Triggers for this task (see below), the disadvantage of the constraint-based approach is that the application and PBD extension mechanism must be more tightly coupled. However, it has the advantages of being less sensitive to screen state (background color, location of the text on the screen, nearby objects), and it can place a rounded rectangle around text at any rotation, oriented in the same direction as the text.

The hardest challenge for the user is figuring out which set of constraints to instantiate in the replacement pattern. It is not necessary to get it right the first time, since it is easy to experiment with the pattern, and make incremental modifications to it.

As discussed in Chapter 12, the same general mechanism can be used to find all nearly connected lines, and connect them. Other examples described elsewhere [Kurlander 92b] show how this technique can make lines nearly tangent to circles precisely tangent, round the corners of polylines by splicing in arcs, and beautify a roughly drawn illustration of a house.

Analyzed by David Kurlander
Task by Richard Potter
See Chapters 12, Chimera; and 15, Macros by example;
the task is described in this Appendix

## Chimera's macro by example facility automates 'Wrap in rounded rectangle'

Using the Chimera editor, the “Wrap in rounded rectangle” task can be automated in a second way. This alternate approach relies on Chimera’s macro by example facility and the editable graphical history representation of command sequences. The macro by example facility can perform this task without modification in Chimera, but assumes a slightly different base functionality than stated in the task description because alignment lines and snap-dragging functionality are assumed. Therefore this analysis shows that had MacDraw II included a PBD component with the power of Chimera’s macro by example, and if MacDraw II included alignment lines and snap-dragging, then it could allow users to automate the “Wrap in rounded rectangle” task.

## Demonstration scenario

Initially we perform the task on an example. We create a text string, and select it to generate distance alignment lines. These lines are a kind of drafting tool used for precise positioning in cooperation with the snap-dragging user interface technique [Bier 86]. Since we would like a margin of 1/4 inch between the box and the text, we create a set of alignment lines 1/4 inch from the edges of the selected text. The drawing cursor is attracted to these lines, and more so to the intersections of multiple lines. We draw a rounded box using these lines, thus giving it the desired margin. Next we select the box, and execute a command to move it below the text.

Sometime after completing this initial example, we realize that the steps performed earlier can be encapsulated into a useful macro. We open up a graphical history window, then find and select the relevant panels. Next we execute a command to generate a Macro Builder window containing these panels.

We would like the string to be an argument to the macro, so we make the panels editable, select the string, give it a name, and execute a command that makes it an argument. A panel appears at the beginning of the Macro Builder window showing the argument declaration. In a similar fashion, we select the widget from a history panel that specified the 1/4 inch margin, and make this margin value an argument too.
