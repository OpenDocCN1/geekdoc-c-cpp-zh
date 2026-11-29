+   - specifies the arguments of the macro

+   - overrides default generalizations (if necessary)

+   - names, saves, and invokes the macro

+   **Communication between the PBD system and the application**
+   Initially the steps of a macro are demonstrated in the editor, without any intervention by the PBD system. The application's own undo/redo component records expressions to move from any application state to the next state, and back again. The PBD system can use these expressions in conjunction with the application to recreate a temporary copy of the application state at any point during the macro. At every step in the macro, the PBD system examines this application state and the commands executed to infer a most likely generalization.

+   **User interface features of the PBD system required for instructing the task**
+   The PBD system allows the user to select commands from the graphical history to be incorporated into the macro. Panels of the macro builder window can be made editable. This allows commands in the history to be changed, and also objects in the panels to be selected as arguments. The PBD system can generate a property sheet for each panel to convey its inferred generalization and to allow the user to change it (though this feature was not needed for this task).

# ## Lessons learned

The advantages and disadvantages of this approach are similar to those of using constraint-based search and replace: details of screen state will not interfere with the macro, however the extension mechanism and application must be more tightly integrated.

While demonstrating the task, we used alignment lines. This made the positioning of the rounded rectangle relative to the text apparent to the PBD system when it came time to generalize the operations. In this example we used alignment lines as a type of tool. The use of tools to make intent explicit is investigated in Chapter 7. In working with Chimera, we have found alignment lines to be particularly useful tools in macro specification for four reasons:

+   1. They are useful in editing; people need not learn their use just for PBD.