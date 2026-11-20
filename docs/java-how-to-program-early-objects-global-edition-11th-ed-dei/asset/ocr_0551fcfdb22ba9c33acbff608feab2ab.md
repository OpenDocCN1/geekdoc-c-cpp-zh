| 13.1 Introduction | 13.5 Cover Viewer App: Data-Driven GUIs with JavaFX Collections |
| :--- | :--- |
| 13.2 Laying Out Nodes in a Scene Graph | 13.5.1 Technologies Overview |
| 13.3 Painter App: RadioButtons, Mouse Events and Shapes | 13.5.2 Adding Images to the App's folder |
| 13.3.1 Technologies Overview | 13.5.3 Building the GUI |
| 13.3.2 Creating the Painter.fxml File | 13.5.4 CoverViewer Subclass of Application |
| 13.3.3 Building the GUI | 13.5.5 CoverViewerController Class |
| 13.3.4 Painter Subclass of Application | 13.6 Cover Viewer App: Customizing ListView Cells |
| 13.3.5 PainterController Class | 13.6.1 Technologies Overview |
| 13.4 Color Chooser App: Property Bindings and Property Listeners | 13.6.2 Copying the CoverViewer App |
| 13.4.1 Technologies Overview | 13.6.3 ImageViewCell Custom Cell Class |
| 13.4.2 Building the GUI | 13.6.4 CoverViewerController Class |
| 13.4.3 ColorChooser Subclass of Application | 13.7 Additional JavaFX Capabilities |
| 13.4.4 ColorChooserController Class | 13.8 JavaFX 9: Java SE 9 JavaFX Updates |
| | 13.9 Wrap-Up |
| Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises |

# ## 13.1 Introduction

This chapter continues our JavaFX presentation1 that began in Chapter 12. In this chapter, you'll:

+   - Use additional layouts (TitledPane, BorderPane and Pane) and controls (RadioButton and ListView).
+   - Handle mouse and RadioButton events.
+   - Set up event handlers that respond to property changes on controls (such as the value of a Slider).
+   - Display Rectangles and Circles as nodes in the scene graph.
+   - Bind a collection of objects to a ListView that displays the collection's contents.
+   - Customize the appearance of a ListView's cells.

Finally, we overview other JavaFX capabilities and mention Java SE 9's JavaFX changes that are discussed in our online Java SE 9 chapters.

# ## 13.2 Laying Out Nodes in a Scene Graph

A layout determines the size and positioning of nodes in the scene graph.

# ### Node Size

In general, a node's size should not be defined explicitly. Doing so often creates a design that looks pleasing when it first loads, but deteriorates when the app is resized or the con-