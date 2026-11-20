m) To create a custom ListView cell format, you must first define a subclass of the Cell-Format generic class (package javafx.scene.control) that specifies how to create a ListView cell.
n) You can build JavaFX GUIs only by using Scene Builder.
o) JavaFX's TableView control (package javafx.scene.control) displays tabular data in rows and columns, and supports user interactions with that data.
p) You can add Labels to a GUI that describe other controls. In such cases, you should set each Label's describesControl property to the specific control the Label describes.

# Answers to Self-Review Exercises

13.1) a) ToggleGroup, b) layout, c) TitledPane, d) javafx.scene.shape, e) On Mouse Dragged, f) On Action, g) StringProperty, h) StringBinding, i) observableList, j) FXCollections, k) cell factory, l) webView, m) accessibility features.

13.2) a) False. In general, a node's size shouldn't be defined explicitly. b) True. c) False. Most JavaFX layout panes use relative positioning. d) True. e) True. False. ToggleGroup method getSelectedToggle returns the Toggle that's currently selected. g) True. b) False. You can also respond to property changes with a property listener, which is an event handler that's invoked when a property's value changes. i) True. j) False. Property bindings are not limited to JavaFX controls. Package javafx.beans.property contains classes that help you to define bindable properties in your own classes. k) True. l) False. To restrict ListView selection changes, you register a listener for the MultipleSelectionModel's selectedItem property. m) False. To create a custom ListView cell format, you must first define a subclass of the ListCell generic class (package javafx.scene.control) that specifies how to create a ListView cell. n) False. Everything you can do in Scene Builder also can be accomplished in Java code. o) True. p) You can add labels to a GUI that describe other controls. In such cases, you should set each Label's labelFor property to the specific control the Label describes.

# Exercises

13.3) (Painter App Modification) Incorporate the RGBA color chooser you created in the Color Chooser app (Section 13.4) into the Painter app (Section 13.3) so that the user can choose any drawing color. Changing a Slider's value should update the color swatch displayed to the user and set the brushColor instance variable to the current Color.

13.4) (Contacts App) Create a Contacts app modeled after the Cover Viewer app (Sections 13.5–13.6). Store the contact information in an observableList of Contact objects. A Contact should contain first name, last name, email and phone number properties (you can provide others). When the user selects a contact from the contacts list, its information should display in a Grid of TextFields. As the information is modified (a Contact's data is updated, a new Contact is added or an existing Contact is deleted), the contacts ListView should display the updates. The ListView should display the Contact's last names.

13.5) (Contacts App Modification) Modify the Contacts app from the preceding exercise to include an image for each Contact. Provide a custom ListView cell factory that displays the contact's full name and picture with the names in sorted order by last name.

13.6) (Tip Calculator Modification) The Tip Calculator app from Section 12.5 does not need a Button to perform its calculations. Reimplement this app to use property listeners to perform the calculations whenever the user modifies the bill amount or changes the custom tip percentage. Also use a property binding to update the Label that displays the tip percentage.