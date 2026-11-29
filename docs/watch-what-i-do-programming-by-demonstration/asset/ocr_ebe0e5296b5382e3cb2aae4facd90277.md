![](bbox=[0.04, 0.12, 0.92, 0.29])

Figure 14. Macro builder window, containing a macro to left-align two rectangles.

Figure 14 shows the resulting macro builder window, with the argument declaration panels just created.

Next we execute a command that chooses default generalizations of all the commands, according to built-in heuristics. Users can view and alter these generalizations. Finally we choose to invoke this macro on another set of rectangles. A macro invocation window appears that allows us to set and view the arguments. We test this macro on a sample scene, and it works as expected. Chapter 15 discusses the many ways that editable graphical histories support the macro definition process.

# Synergy

The techniques discussed in the last sections automate several different types of editor repetition, and though they may at first seem unrelated, they actually fit together in a coherent whole with synergistic relationships. Figure 15 is a graph with the five techniques represented as nodes, and edges that indicate which components are related to one another. The edges on the left show components that are currently related in Chimera, and those on the right show other relationships that might be established in the future.

Listed below are the existing relationships between the components:

+   - Constraint-based search and replace is an extension to graphical search and replace allowing geometric relationships to be sought and changed.

+   - Constraint-based search and replace infers constraints from static scenes. Constraints from multiple snapshots infer constraints from dynamic scenes, since static scenes often contain insufficient information.