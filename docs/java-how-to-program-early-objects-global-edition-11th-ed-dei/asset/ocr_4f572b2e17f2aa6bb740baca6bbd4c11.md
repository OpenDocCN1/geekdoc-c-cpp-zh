# 12.5.2 Technologies Overview

This section introduces the technologies you’ll use to build the Tip Calculator app.

# Class Application

The class responsible for launching a JavaFX app is a subclass of Application (package javafx.application). When the subclass’s main method is called:

+   1. Method main calls class Application’s static launch method to begin executing the app.
+   2. The launch method, in turn, causes the JavaFX runtime to create an object of the Application subclass and call its start method.
+   3. The Application subclass’s start method creates the GUI, attaches it to a Scene and places it on the Stage that start receives as an argument.

# Arranging JavaFX Components with a GridPane

Recall that layout containers arrange JavaFX components in a Scene. A GridPane (package javafx.scene.layout) arranges JavaFX components into columns and rows in a rectangular grid.

This app uses a GridPane (Fig. 12.9) to arrange views into two columns and five rows. Each cell in a GridPane can be empty or can hold one or more JavaFX components, including layout containers that arrange other controls. Each component in a GridPane can span multiple columns or rows, though we did not use that capability in this GUI. When you drag a GridPane onto Scene Builder’s content panel, Scene Builder creates the GridPane with two columns and three rows by default. You can add and remove columns and rows as necessary. We’ll discuss other GridPane features as we present the GUI-building steps. To learn more about class GridPane, visit:

> https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html

![](bbox=[0.35, 0.67, 0.63, 0.89])

Fig. 12.9 | Tip Calculator GUI’s GridPane labeled by its rows and columns.