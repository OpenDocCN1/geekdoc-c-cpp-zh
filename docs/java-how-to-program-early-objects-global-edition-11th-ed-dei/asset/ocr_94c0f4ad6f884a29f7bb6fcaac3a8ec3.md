+   - The space between a node's contents and its top, right, bottom and left edges is known as the padding, which separates the contents from the node's edges. To set the padding, select the node, then in the Inspector's Layout section set the Padding property's values.
+   - You can specify the default amount of space between a GridPane's columns and rows with its Hgap (horizontal gap) and Vgap (vertical gap) properties, respectively.
+   - You can type in a TextField only if it's "in focus"—that is, it's the control that the user is interacting with. When you click an interactive control, it receives the focus. Similarly, when you press the Tab key, the focus transfers from the current focusable control to the next one—this occurs in the order the controls were added to the GUI.

# Section 12.5.4 TipCalculator Class

+   - To display a GUI, you must attach it to a Scene, then attach the Scene to the Stage that's passed into Application method start.
+   - By default, the Scene's size is determined by the size of the scene graph's root node. Overloaded versions of the Scene constructor allow you to specify the Scene's size and fill (a color, gradient or image), which appears in the Scene's background.
+   - Stage method setTitle specifies the text that appears in the Stage window's title bar.
+   - Stage method setScene places a Scene onto a Stage.
+   - Stage method show displays the Stage window.

# Section 12.5.5 TipCalculatorController Class

+   - The RoundingMode enum of package java.math is used to specify how BigDecimal values are rounded during calculations or when formatting floating-point numbers as Strings.
+   - Class NumberFormat of package java.text provides numeric formatting capabilities, such as locale-specific currency and percentage formats.
+   - A Button's event handler receives an ActionEvent, which indicates that the Button was clicked. Many JavaFX controls support ActionEvents.
+   - Package javafx.scene.control contains many JavaFX control classes.
+   - The #FXML annotation preceding an instance variable indicates that the variable's name can be used in the FXML file that describes the app's GUI. The variable names that you specify in the controller class must precisely match the f:id values you specified when building the GUI.
+   - When the FXMLLoader loads an FXML file to create a GUI, it also initializes each of the controller's instance variables that are declared with #FXML to ensure that they refer to the corresponding GUI components in the FXML file.
+   - The #FXML annotation preceding a method indicates that the method can be used to specify a control's event handler in the FXML file that describes the app's GUI.
+   - When the FXMLLoader creates an object of a controller class, it determines whether the class contains an initialize method with no parameters and, if so, calls that method to initialize the controller. This method can be used to configure the controller before the GUI is displayed.
+   - An anonymous inner class is a class that's declared without a name and typically appears inside a method declaration.
+   - Since an anonymous inner class has no name, one object of the class must be created at the point where the class is declared.
+   - An anonymous inner class can access its top-level class's instance variables, static variables and methods but has limited access to the local variables of the method in which it's declared—it can