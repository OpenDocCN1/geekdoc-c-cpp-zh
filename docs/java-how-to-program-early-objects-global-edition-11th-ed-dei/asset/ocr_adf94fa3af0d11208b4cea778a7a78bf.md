# Summary

# Section 13.2 Laying Out Nodes in a Scene Graph

+   - A layout determines the size and positioning of nodes in the scene graph.
+   - In general, a node’s size should not be defined explicitly.
+   - In addition to the width and height properties associated with every JavaFX node, most JavaFX nodes have the properties prefWidth, prefHeight, minWidth, minHeight, maxWidth and maxHeight that specify a node’s range of acceptable sizes as it’s laid out within its parent node.
+   - The minimum size properties specify a node’s smallest allowed size in points.
+   - The maximum size properties specify a node’s largest allowed size in points.
+   - The preferred size properties specify a node’s preferred width and height that should be used by a layout in most cases.
+   - A node’s position should be defined relative to its parent node and the other nodes in its parent.
+   - Layout panes are container nodes that arrange their child nodes in a scene graph relative to one another, based on their sizes and positions.
+   - Most JavaFX layout panes use relative positioning.

# Section 13.3.1 Technologies Overview

+   - RadioButtons function as mutually exclusive options.
+   - You add multiple RadioButtons to a ToggleGroup to ensure that only one RadioButton in a given group is selected at a time.
+   - If you programmatically create a ToggleGroup (rather than declaring it in FXML), you can call RadioButton’s setToggleGroup method to specify its ToggleGroup.
+   - A BorderPane layout container arranges controls into one or more of five regions—top, right, bottom, left and center. The top and bottom areas have the same width as the BorderPane. The left, center and right areas fill the vertical space between the top and bottom areas. Each area may contain only one control or one layout container that, in turn, may contain other controls.
+   - All the areas in a BorderPane are optional. If the top or bottom area is empty, the left, center and right areas expand vertically to fill that area. If the left or right area is empty, the center expands horizontally to fill that area.
+   - A TitledPane displays a title at its top and is a collapsible panel containing a layout node, which in turn contains other nodes.
+   - The javafx.scene.shape package contains various classes for creating 2D and 3D shape nodes that can be displayed in a scene graph.
+   - Nodes are attached to an Pane layout at a specified x-y coordinate measured from the Pane’s upper-left corner.
+   - JavaFX nodes support various mouse events.
+   - JavaFX supports other types of input events, such as touch-oriented events and key events.
+   - Each JavaFX control has a setUserData method that receives an Object. You can use this to store any object you’d like to associate with that control—typically this object is used when responding to the control’s events.

# Section 13.3.2 Creating the Painter.fxm1 File

+   - If you already have an FXML file open in Scene Builder, you can choose File > New to create a new FXML file, then save it.