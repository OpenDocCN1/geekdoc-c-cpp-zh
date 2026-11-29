
![](img/51caaf34f55bf35295cd6b52b928f8ff_306_0.png)

Figure 11. Operations added in place, in a history panel, to make a fancier arrow.

Editable graphical histories can be used to review the operations in a session, and to undo or redo a sequence of these operations. For example, we would like to apply to the upper rectangle the commands that set the fill color, stroke width, and line color of the lower one. We find the relevant panels in the history, and select them. In Figure 10, we have selected the fourth through sixth panels. The panel selections are indicated by white labels on a black background. We did not include the third panel depicting the selection of the original rectangle, since we want to apply these commands to a different object. After selecting the upper rectangle, we replay these commands verbatim by executing the Redo-Selected-Panels command, and the top rectangle changes appropriately.

![](img/51caaf34f55bf35295cd6b52b928f8ff_306_1.png)

Figure 12. The scene of Figure 8, after the modifications described in this section.

Editable graphical histories reduce repetition in Chimera by forming an interface to a redo facility. Chimera also has a mechanism for inserting new commands at any point in the history, which reduces repetition in a subtler manner. The histories can be made editable, which replaces each static panel with a graphical editor canvas. The panels can be edited and a command invoked to propagate these changes into the history. To insert new commands in the middle of the history, the system undoes subsequent commands, executes the new commands, and redoes the old ones. Since redo is being performed, repetition is automated. As an example, we make the panels editable, and modify the last panel of the first row of Figure 9 to draw a fancier arrowhead and change the width of the arrow's base. The new panel is shown in Figure 11. We modify this history panel rather than the editor scene directly, since at this point in time the arrow is still aligned with the grid axes and later the change would be more difficult. Propagating these changes into the history results in the new scene shown in Figure 12. [Kurlander 90] contains a more detailed treatment of this history representation.

## Graphical Macros by Example

The basic redo operation discussed in the last section is limited in that it can only play back commands verbatim. Command sequences executed in one application context often lack the generality to perform the same high-level function in others. The process of generating a procedure by demonstrating a task in an application is called programming by demonstration, and one of the major challenges involves generalizing the demonstrated commands to work in different contexts. Another challenge is in providing a visual representation of these programs. Chimera includes a programming by demonstration or macro by example component that uses editable graphical histories as its visual representation for reviewing, editing, and generalizing the program, as well as reporting errors.

![](img/51caaf34f55bf35295cd6b52b928f8ff_307_0.png)

Figure 13. Graphical history showing the creation of two rectangles, and the left-alignment of the top rectangle with the bottom one.

For example, consider an editing task in which we left-align two rectangles. The steps are captured in the graphical history of Figure 13. Initially we create the two rectangles (panels 1 and 2). Next we turn on 0 and 90 degree slope alignment lines (panels 3 and 4), and select the upper left corner of the bottom rectangle (panel 5) and lower right corner of the top rectangle (panel 6) to generate these lines. Finally we select the top rectangle, and drag it until it snaps to the appropriate intersection of two alignment lines (panel 7).

At some later time we realize that these operations are generally useful, and decide to encapsulate them in a macro. There is no need to repeat the operations in a special learning mode. We scroll through the history, find the relevant panels, and execute a command to turn them into a macro. Here we select all the panels, except those showing the Add-Box commands, since we want the boxes to be arguments to the macro. A macro-builder window appears, containing the panels that were selected in the history window.

In the next step we choose the arguments of the macro. To do this we make the panels editable which allows objects in the panels to be selected. We select an instance of each argument, give it a name, and invoke the Make-Argument command. This appends argument declaration panels at the beginning of the history. Here we select the lower left rectangle from a panel, name it "fixed" since it doesn't move, and execute Make-Argument. We do the same for the other rectangle, but call it "moved" since this is the rectangle that was translated.

![](img/51caaf34f55bf35295cd6b52b928f8ff_308_0.png)

Figure 14. Macro builder window, containing a macro to left-align two rectangles.

Figure 14 shows the resulting macro builder window, with the argument declaration panels just created.

Next we execute a command that chooses default generalizations of all the commands, according to built-in heuristics. Users can view and alter these generalizations. Finally we choose to invoke this macro on another set of rectangles. A macro invocation window appears that allows us to set and view the arguments. We test this macro on a sample scene, and it works as expected. Chapter 15 discusses the many ways that editable graphical histories support the macro definition process.

## Synergy

The techniques discussed in the last sections automate several different types of editor repetition, and though they may at first seem unrelated, they actually fit together in a coherent whole with synergistic relationships. Figure 15 is a graph with the five techniques represented as nodes, and edges that indicate which components are related to one another. The edges on the left show components that are currently related in Chimera, and those on the right show other relationships that might be established in the future.

Listed below are the existing relationships between the components:

- Constraint-based search and replace is an extension to graphical search and replace allowing geometric relationships to be sought and changed.
- Constraint-based search and replace infers constraints from static scenes. Constraints from multiple snapshots infer constraints from dynamic scenes, since static scenes often contain insufficient information.

![](img/51caaf34f55bf35295cd6b52b928f8ff_309_0.png)

Figure 15. Relationships between the five techniques. Edges on the left represent existing relationships, and those on the right potential relationships.

- Editable graphical histories form the visual representation for Chimera's macro by example facility.
- Graphical search provides an iteration construct for macros by example. The system can execute a macro for all objects fitting a given graphical description.

Listed next are relationships that could potentially link the components:

- Graphical search could be used by the system to find unique scene objects to serve as landmarks in the graphical history panels. Graphical search and replace operations could also be represented in the graphical history.
- Constraint-based search and replace operations could be represented in the graphical history.
- Constraint-based search and replace could be used to define higher-level semantic operations to be understood by the macro system. For example, using constraint-based search and replace we can currently define a rule to bisect all nearly bisected angles. When the system sees that an angle is being bisected using lower level commands, it could then assume that one possible generalization of the command sequence is angle bisection.
- Constraint inferencing from multiple snapshots could be represented in the graphical history.
- Constraint inferencing from multiple snapshots could be used to find which constraints are invariant during a graphical macro, and these invariants could be enforced.

The relationships between the components are numerous, and interestingly Figure 15 would be a complete graph if it were not for the missing edge between graphical search and replace and constraints from multiple snapshots.

## Acknowledgments

Steven Feiner advised me during this research and made many helpful suggestions. Eric Bier collaborated with me in developing graphical search and replace, and introduced me to the wonderful world of graphical editing. This research was partially funded by a grant from the IBM Watson Research Center.
