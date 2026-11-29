replacement and adds new objects constrained to existing objects (in this case the rectangle is added).

The search and replace pattern is now defined to match on any text and place a rounded rectangle around it. Several other different, but semantically equivalent, sets of constraints could have been chosen instead. The user can invoke this newly defined replacement everywhere in the scene, or at a particular location. This rule can be saved in an archive for future use.

# Contributions by the scenario components

Various components of the scenario contribute to automating this task:

+   - Base functionality of the application (Chimera)
+     - commands to create text and rectangle
+     - commands to create the search and replace examples (can be drawn within the editor panels of the MatchTool or copied from another scene)
+     - component to add and solve constraints (this could be provided by the PBD system, but is in Chimera because it is useful during ordinary editing)

+   - Base functionality of the PBD system
+     - searches for objects matching a set of graphical or geometric properties
+     - replaces a specified set of properties with new values

+   - Contribution of the user
+     - draws or copies sample search and replace objects, possibly with constraints
+     - declares which properties of these objects are significant
+     - sets search and replace parameters to control details of the matching and substitution process
+     - specifies the location for the search

+   - Communication between the PBD system and the application
+     - during search and replace, MatchTool 2 reads the display list of three graphical editors: the search pane, the replace pane, and the main editor
+     - during the replace, MatchTool 2 invokes editor methods to change the properties of objects in the main editor scene, add new objects, and delete existing ones; it can also invoke editor methods to add or delete constraints, and solve the constraint system